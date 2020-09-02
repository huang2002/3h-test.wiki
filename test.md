# test

```ts
type TestCaseCallback = (context: TestContext) => void;
interface TestCaseDescription {
    options: TestContextOptions;
    callback: TestCaseCallback;
}
interface TestCases {
    [name: string]: TestCaseCallback | TestCaseDescription;
}

/**
 * Run given tests and print results to console
 * (note that the options in the test case description
 * will override the default options directly)
 */const test: (defaultOptions: TestContextOptions | null, testCases: TestCases) => Promise<void>;
```
