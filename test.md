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
type TestOptions = Partial<{
    /**
     * Default options for test contexts
     */
    defaultOptions: TestContextOptions | null;
    /**
      * Whether to print more info
      * @default true
      */
    verbose: boolean;
}>;

/**
 * Run given tests and print results to console
 * (note that the options in the test case description
 * will override the default options directly)
 */const test: (options: TestOptions | null, testCases: TestCases) => Promise<void>;
```
