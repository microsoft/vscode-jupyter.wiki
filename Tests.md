### Types of tests

There are two types of tests in the jupyter extension
- Unit
- Integration

Unit tests are in files under the `src\tests` ending with the extension `*.unit.test.ts`
Integration tests are in files under the 'src\tests' folder ending with the extension `*.vscode.*.test.ts`

Unit tests are generally written to test stateless complicated internal logic. We don't generally unit test everything.
Integration tests are generally written for every use case that we might have. We attempt to have an integration test for every use case.

### How to write a new unit test

Writing unit tests is pretty straightforward but there are some things to consider.

#### Unit test file

The unit test for a particular class/file should have the same name as the class under test but end with `unit.test.ts` instead. This makes it get picked up automatically when our tests run.

#### Test structure

They generally follow a pattern like so:

```typescript
suite(`My new unit test', () => {
    let foo: IFoo;

    setup(() => {
       // setup mocks
       foo = mock(FooClass); // Using ts-mockito to mock
       when(foo.bar).thenReturn(true);
    });

    test(`Test baz`, async () => {
       const baz = new Baz(foo);
       assert.ok(baz.bar, `Bar is not correct');
    });
});
```

Mostly we use [ts-mockito](https://github.com/microsoft/vscode-jupyter/blob/dabbf13b1d0bfe774a9a479f2be6785f6c580513/src/test/datascience/jupyter/jupyterConnection.unit.test.ts#L83) to generate mock objects and [sinon](https://github.com/microsoft/vscode-jupyter/blob/8955327486f9c95cd36c9391a6c0b171d8f8a299/src/test/datascience/interpreters/environmentActivationService.vscode.test.ts#L116) to stub out method calls. 

#### Try to test public interface

In unit tests we try to follow the pattern of testing the public output of a particular class or function. Embedding internal details of a function class into a unit test ends up meaning the test is a copy of the function itself and makes it hard to maintain.

#### Debugging a unit test failure

When a unit test fails (or you're just starting to write one), you can debug the test.

From the debug drop down in VS code, pick this launch.json entry: 

![image](https://user-images.githubusercontent.com/19672699/179853329-4d99c791-115b-4bba-acfa-1176c83df35a.png)

Then click on the gear icon and edit the `--grep` parameter to match your test.

You should be able to set a breakpoint directly in the test code.

### How to write a new integration test

Integration tests look very similar to unit tests but just test higher level functionality:

Example test - widget loads
```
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

```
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

- What a failure looks like
- Data we capture
- Looking at logs
- Adding new log data
- Looking at the test notebook