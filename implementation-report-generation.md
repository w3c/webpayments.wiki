## Run the Tests in your Browser of Choice

1. Visit the [test runner](https://w3c-test.org/tools/runner/index.html) with your browser of choice.
1. Unselect Reftests and Manual tests. 
1. Run path under "/payment-request/"
1. When you run the test, an initially blank window opens.
1. When the tests finish running, download the resulting JSON file and name it "CCNN", where "CC" are the browser initials and NN is the version number. Initials are FF (Firefox), CH (Chrome), ED (Edge), SF (Safari), and SI (Samsung Internet). So, for example, Firefox 63 would be "FF63". 
1. Send a pull request with the new JSON file to [the payment request test repo](https://github.com/w3c/test-results/tree/gh-pages/payment-request).

## Generate the report

### Prerequisites

1. The report is generated using [wptreport](https://www.npmjs.com/package/wptreport), so, install: 
```BASH
npm install -g wptreport
```
2. Git clone the following repository:
```BASH
git clone git@github.com:w3c/test-results.git
```

### Generating the report

1. In the "test-results" repo, navigate to the "payment-request" directory and run `wptreport` without any arguments. It does not take long to run. It will update "all.html" (and typically other files in the directory). 
2. Commit changed files; do a pull request.