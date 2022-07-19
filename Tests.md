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

### How to debug an integration test locally

### How to debug an integration test during CI

- What a failure looks like
- Data we capture
- Looking at logs
- Adding new log data
- Looking at the test notebook