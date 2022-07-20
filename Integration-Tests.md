### How to write a new integration test

Integration tests look very similar to [unit tests](https://github.com/microsoft/vscode-jupyter/wiki/Unit-Tests) but test higher level functionality.

Example test - widget loads
```typescript
    test('Can run a widget notebook (webview-test)', async function () {
        const { notebook, editor } = await openNotebook(testWidgetNb);
        await waitForKernelToGetAutoSelected(editor, PYTHON_LANGUAGE);
        const cell = notebook.cellAt(0);

        // This flag will be resolved when the widget loads
        const flag = createDeferred<boolean>();
        flagForWebviewLoad(flag, vscodeNotebook.activeNotebookEditor?.notebook!);

        // Execute cell. It should load and render the widget
        await runCell(cell);
        await waitForCellExecutionToComplete(cell);

        // Wait for the flag to be set as it may take a while
        await waitForCondition(
            () => flag.promise,
            defaultNotebookTestTimeout,
            'Widget did not load successfully during execution'
        );
    });
```

#### High level helpers

Integration tests tend to look like unit tests, but they use higher level rollup functions to do a lot of their work.

Some of the more useful things are described below:

- [waitForCondition](https://github.com/microsoft/vscode-jupyter/blob/1aaa75995d7ab0ce3bb7f3c5b727e03df92c467c/src/test/common.ts#L42) - generic way to wait for something to be true. Generally use this instead of just asserting something happened due to the nature of VS code being very async. 
- [waitForCellExecutionToComplete](https://github.com/microsoft/vscode-jupyter/blob/19e19a4342695586448ff5a5ad3c4aae545bfa8d/src/test/datascience/notebook/helper.ts#L602) - similar to waitForCondition, this waits for a cell to complete but in a manner that doesn't assume as soon as execution is done, the UI is updated. 
- [waitForKernelToGetAutoSelected](https://github.com/microsoft/vscode-jupyter/blob/19e19a4342695586448ff5a5ad3c4aae545bfa8d/src/test/datascience/notebook/helper.ts#L470) - similar to waitForCondition, this waits for a kernel to get selected. 
- [ITestWebViewHost](https://github.com/microsoft/vscode-jupyter/blob/3236ec1dd175d3aef9b8471ded70e3637419f7c0/src/test/datascience/testInterfaces.ts#L6) - custom web view that allows pulling back the html rendered. This allows the testing of changes to a webview.
- [Common Test API](https://github.com/microsoft/vscode-jupyter/blob/1aaa75995d7ab0ce3bb7f3c5b727e03df92c467c/src/test/common.ts#L168) - set of functions to do things like get an object in the DI container, capture a screenshot during a failing test, start a remote jupyter server.

#### Integration test file name

Like unit tests, integration tests should end with `*.vscode.*.test.*.ts`, but there are differences beyond that. 

Here's an example:

```
src\test\datascience\kernelProcess.vscode.test.node.ts
```

This test is:
- For testing kernel process creation/destruction etc
- an integration test (has .vscode.*.test.*.ts in it)
- a node only test (ends with .node.ts)

Another example:

```
src\test\datascience\interactiveWindow.vscode.common.test.ts
```

This test is:
- For testing the interactive window
- an integration test (has .vscode.*.test.*.ts in it)
- Works in both web and node (has *.common.test.*.ts in it)

### How to debug an integration test locally

Integration tests are slightly more complicated to debug. They usually make assumptions about your system in order to run. 

#### Setup

To setup for integration tests you'll need:
- Python extension installed into your version of VS code
- Python environment with jupyter installed
- 3 python venvs (created with this [file](https://github.com/microsoft/vscode-jupyter/blob/rchiodo/kernel_class_docs/src/test/datascience/setupTestEnvs.cmd))
- Have built all of the test files (`Compile` build task will do this)

#### Start Debugging

There's a launch.json entry that you pick here:

![image](https://user-images.githubusercontent.com/19672699/179856887-46bfd359-1aa2-4d5f-ad75-99c9a7d71b07.png)

If you edit the json for that entry, you can setup a bunch of stuff:

```jsonc
        {
            // Run this first: https://github.com/microsoft/vscode-jupyter/blob/main/src/test/datascience/setupTestEnvs.cmd
            // Then specify either a grep below or mark a test as 'test.only' to run the test that's failing.
            "name": "Tests (Jupyter+Python Extension installed, *.vscode.test.ts)",
            "type": "extensionHost",
            "request": "launch",
            "runtimeExecutable": "${execPath}",
            "args": [
                "${workspaceFolder}/src/test/datascience",
                "--enable-proposed-api",
                "--extensionDevelopmentPath=${workspaceFolder}",
                "--extensionTestsPath=${workspaceFolder}/out/test/index.node.js"
            ],
            "env": {
                "VSC_JUPYTER_FORCE_LOGGING": "1",
                "VSC_JUPYTER_CI_TEST_GREP": "", // Leave as `VSCode Notebook` to run only Notebook tests.
                "VSC_JUPYTER_CI_TEST_INVERT_GREP": "", // Initialize this to invert the grep (exclude tests with value defined in grep).
                "CI_PYTHON_PATH": "", // Update with path to real python interpereter used for testing.
                "VSC_JUPYTER_CI_RUN_NON_PYTHON_NB_TEST": "", // Initialize this to run tests again Julia & other kernels.
                "VSC_JUPYTER_WEBVIEW_TEST_MIDDLEWARE": "true", // Initialize to create the webview test middleware
                "VSC_JUPYTER_LOAD_EXPERIMENTS_FROM_FILE": "true",
                // "TF_BUILD": "", // Set to anything to force full logging
                "TEST_FILES_SUFFIX": "*.vscode.test,*.vscode.common.test",
                "VSC_JUPYTER_REMOTE_NATIVE_TEST": "false", // Change to `true` to run the Native Notebook tests with remote jupyter connections.
                "VSC_JUPYTER_NON_RAW_NATIVE_TEST": "false", // Change to `true` to run the Native Notebook tests with non-raw kernels (i.e. local jupyter server).
                "XVSC_JUPYTER_INSTRUMENT_CODE_FOR_COVERAGE": "1",
                "XVSC_JUPYTER_INSTRUMENT_CODE_FOR_COVERAGE_HTML": "1", //Enable to get full coverage repor (in coverage folder).
                "VSC_JUPYTER_EXPOSE_SVC": "1"
            },
            "sourceMaps": true,
            "outFiles": ["${workspaceFolder}/out/**/*.js", "!${workspaceFolder}/**/node_modules**/*"],
            "preLaunchTask": "Compile",
            "skipFiles": ["<node_internals>/**"],
            "presentation": {
                "group": "2_tests",
                "order": 6
            }
        },

```

The settings here tend to map to environment variables used by the test [runner](https://github.com/microsoft/vscode-jupyter/blob/f548f400e26a6ed9fea1e2908fbc53aa25861f94/src/test/index.node.ts#L222). 

#### Troubleshooting debugging

**Problem**: Test doesn't fail the same way as it did on CI.

Solution: You might not have your environment setup correctly. Try debugging the test setup or suite setup to see if something fails earlier.

**Problem**: Test passes some of the time

Solution: Make sure the test is waiting for the assertions it's making. Sometimes expected outcomes are async. 

Solution (2): Test may also be dependent upon a previous test to cause it to fail. See what test comes before it and try running that one too.


### How to debug an integration test during CI

You might hit a case were you can't get a test to fail locally (or the same way) but it continuously fails on CI. There are a number of steps you can take to determine what the problem might be.

#### Screen Capture

Most of the tests support capturing a [screenshot](https://github.com/microsoft/vscode-jupyter/blob/1aaa75995d7ab0ce3bb7f3c5b727e03df92c467c/src/test/datascience/debugger.vscode.test.ts#L76) when a test fails. (If not you can add a capture to the test teardown).

In the CI output, this should generate something like so in the Summary:

![image](https://user-images.githubusercontent.com/19672699/179860107-bfde8f4e-5a9d-4c46-82d7-2e104aa43a44.png)

If you download that file, it will contain a series of PNGs for different test failures. The screenshot should show the state of VS code when the test failed (but before it closes all the notebooks). 

Here's an example:

![image](https://user-images.githubusercontent.com/19672699/179860258-e7038f77-19fc-4aac-8b54-9e4a4f625564.png)

This test failure looks like the interactive window is picking the wrong kernel and tried to show a modal dialog to install something.

#### Using the test failure notebook

Another way to debug a test failure is to download the generated test failure notebook. It looks like this in the artifacts:

![image](https://user-images.githubusercontent.com/19672699/179860417-75da85c4-9cad-4b58-9cef-81d5c5b04a37.png)

That notebook should contain a cell for every test run, and all of the logging output for a test that failed along with a screenshot of VS Code at the point the test failed.

Here's an example of a test failure in the notebook:

![image](https://user-images.githubusercontent.com/19672699/179861076-724a674a-61f8-4e2b-9326-a337365fcc0c.png)


#### Using the logging output

Every spot in the code where we call [traceInfo](https://github.com/microsoft/vscode-jupyter/blob/c23df7d7e9bdc8316c87736e0001b6b2b90ce406/src/platform/logging/index.ts#L64) or [traceInfoIfCI](https://github.com/microsoft/vscode-jupyter/blob/c23df7d7e9bdc8316c87736e0001b6b2b90ce406/src/platform/logging/index.ts#L64) should generate an entry in the CI test log.

Searching through this can be hard though. 

General tips:
- Try to see what the test was last doing. Example failure: `Error: Cell 1 did not complete successfully, State = 1`. This means the cell didn't execute. Probably the wrong kernel was picked. Look at the screenshot for the failure to determine what it tried to do.
- Go to the bottom of the log for a test (test notebook is good for this as it will be the last entry in a cell) and start building a picture in your head of what might have happened. Compare that picture to what the test is actually doing. Generally you'll have to search for log messages in the source to see what the code was doing to generate that trace info.
- Add more logging around where you think the error is (probably with traceInfoIfCI) and rerun the test. It can be super helpful to do this in the test code itself so you know exactly how far the test got before failure.
