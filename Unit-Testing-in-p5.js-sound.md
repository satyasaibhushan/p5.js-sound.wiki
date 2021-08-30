# Table of Contents
  * [Intro](#intro)
  * [Running the tests](#running-the-tests)
     * [Running only one test/suite](#running-only-one-testsuite)
     * [skipping a test/suite](#skipping-a-testsuite)
  * [Infrastructure](#infrastructure)
     * [Frameworks](#frameworks)
     * [Environments](#environments)
        * [1.In browser](#1-in-browser)
        * [2.Headless testing using puppeteer](#2-headless-testing-using-puppeteer)
        * [3.Headless testing using karma](#3-headless-testing-using-karma)
  * [Adding new tests](#adding-new-tests)


# Intro

Unit test is a way of testing a unit - the smallest piece of code that can be logically isolated in a system. Unit tests are vital to a codebase as they ensure that individual components work as intended. They not only make the code more consistent but also ensures that any addition of new code won’t break the existing one.  
  
You can refer to [this](https://codeburst.io/javascript-unit-testing-using-mocha-and-chai-1d97d9f18e71) article for a good intro to unit testing.  
  

In this page, you will learn about the unit testing architecture of this library and also about how to run the tests. You will also learn how to contribute to the library's testing by adding new unit tests.   
# Running the tests
To run the tests, you need to clone the library into your local computer. You can follow [these](https://github.com/processing/p5.js-sound/wiki/Contribute#installation) instructions to setup.

Once the setup is done, open the terminal and go to the root directory 
   ```
   cd p5.js-sound
   ```
Once you are in the repo's root, use the following command to run the tests in your terminal
   ```
   grunt test
   ```

You can learn about the different types of testing environments [here](#environments).

 ## Running only one test/suite

   While writing your own tests, testing only one test case or only one suite will come in handy.
   To run only a single test or suite, you can append `.only` to the function.

   For example,
   to test only one suite, say `delay.js`, you can change the describe statement in `test/tests/p5.Delay.js` from
   ``` js
    describe('p5.Delay', function () {
     // some test cases
   })
   
   ```  
to  
   ``` js
   describe.only('p5.Delay', function () {
   // some test cases
   })
   ```

 Similarly to run only one test, you can change the `it` function of that test to 
 ``` js
 it.only('', function () {

 })
 ```

 You can read more about this [here](https://mochajs.org/#exclusive-tests)


 ## Skipping a test/suite
 This feature is the inverse of `.only()`.  

 Some times, when you are unsure of a test case or a suite, you can skip that test/suite by using `skip`.By appending `.skip()`, you may tell Mocha to ignore test case(s)
 You can read more about this [here](https://mochajs.org/#inclusive-tests)


# Infrastructure
  
  You can see the file structure of the testing folder below :  


<img src="https://github.com/processing/p5.js-sound/raw/main/docs/wiki-assets/file-architecture.png" alt="file structure of p5.js-sound library's test folder" width="200"/>


  

* Everything related to the testing is located in the `/test` folder.
* All the tests are located in the `/test/tests` folder. 

  * If you are trying to add a new test file, make sure it follows the existing conventions.  
  For example, if you want to write tests for `/src/audiocontext.js`, the test file should be named as `p5.AudioContext.js` (except main.js),
  * keep in mind that file name should follow CamelCasing
* All the audio samples, that are used in testing are located in the `/test/testAudio` folder. 
* All the grunt tasks need for test automation are located in the `/test/tasks` folder. 
* The setup and some configuration options to run the tests are created in `/test/setup.js` file.
* All the test files are added to the `spec` array in `/test/tests.js` file.

 ## Frameworks
  * We use [mocha](https://mochajs.org/) for structuring and running our unit tests. 
  *  We use [chai's](https://www.chaijs.com/api/assert/) assert (and expect) to write individual statements about how code should behave.
  *  We use [puppeteer](https://pptr.dev/) to run headless tests.
  *  We also use [karma-js](https://karma-runner.github.io/latest/index.html) to run headless tests.


## Environments
  We can run the tests in 3 environments.

 ### 1. In browser  
<img src="https://github.com/processing/p5.js-sound/raw/main/docs/wiki-assets/browser-tests.png" alt="a screenshot of the tests run in browser environment" width="800"/>

It is useful to run tests in the browser, especially when trying to debug test failures on different browsers.
 To run the tests in the browser:

 1. Run the connect server. `grunt serve` or `python -m SimpleHTTPServer`
 2. Open `localhost:8000/test` in your favourite web browser, or multiple browsers.

 Optionally, you can also run `npm run dev` so that the library is updated while you are coding and also the server stay connected.
The code for the testing in browser can be found in `test/index.html`

You can learn more about running mocha in browser [here](https://mochajs.org/#running-mocha-in-the-browser)

### 2. Headless testing using puppeteer  
 <img src="https://github.com/processing/p5.js-sound/raw/main/docs/wiki-assets/mocha-chrome-tests.png" alt="a screenshot of terminal showing the tests run in headless-puppeteer environment" width="700"/>  
  
You can run tests in the terminal using headless chrome so that you do not have to open a browser.
You can also see the status of the tests being run in the terminal.

To run the tests in headless chrome, you can use the following command in the terminal:
```
grunt test
```
The code for testing in headless chrome can be found in `test/tasks/mocha-chrome.js` which is loaded as a grunt test and `test/headless-test.html`


### 3. Headless testing using karma

You can also run tests in the terminal using karma-js. The difference between this environment and the headless chrome is that the test files are bundled using webpack while using karma. So, the tests are more consistent while run using karma. Hence, we can use this method to automate in github continuous integration in future.

You cannot see the status of tests while running the tests in this method.

To run the tests using karma, you can use the following command in the terminal:
```
npm run karma
```
The code for testing in headless chrome can be found in root folder, `karma.conf.js`.


# Adding new tests
 If you want to write new unit tests to the library, check if there already exists a test file for the file you want to test.   
 For example, if you want to write tests for a function in `src/fft.js`, check if there is a file in the `test/tests` folder called `p5.FFT.js`. If not, you can add the file and be the first to test that file.

If you have added a new file for testing, you also have to add that file in the `spec` array in `test/tests.js` file for it to run with all other tests.


If you are adding a new file for testing, another point to keep in mind is that you have to follow the existing conventions of writing tests to maintain consistency across the library, which are:

 * You have to include the file name in the `describe` function.
 * You have to include the expected behaviour of the test behaviour in `it` function.
   * You have to write the behaviour so that the sentence makes sense when reading it together with 'it'.
   * For example, if you are testing if a function can start and stop an audio node, the `it` function should be
    ``` js
     it('can be started and stopped', function () {
     
     })
    ```
    * As you can see the sentence 'it can be started and stopped' makes sense 
 * If you are testing a Class, you can add another level of suite which tests all the methods of that class, which can be found in almost all the files

To demonstrate, let's take the file `src/effect.js`. To add tests to this file, we first check the `test/tests` folder if there is a file for `effect.js`. If not, we create a file called `p5.Effect.js` in this folder. We should also remember to add this file in the `spec` array in `test/tests.js`.  
  
Now, lets add tests to a function called `drywet` in this file. To do that, we need to understand the functionality of that function.  
**Expected Behaviour:** It takes one argument, the desired dry/wet value. If the value is passed, it sets the dry/wet value and returns the value set. If value is not passed, it simply returns the existing dry/wet value. The initial value of dry/wet is 1.
  
So, the possible test cases can be:  
1. Initially when no argument is passed, it should return 1
2. If a value is passed, it should set the value to that value.
3. If dry/wet value is set and no argument is passed, it should return that value.
4. If you can think of more, go ahead and add tests for them!
  
Now, to test these functions,
We can create a test suite in `p5.Effect.js` to test this method. So, after adding these tests, the test file may look like this:  
``` js
 describe('p5.Effect', function () {
   describe('drywet', function () {
     it('should have an initial value of 1', function () {
       // write test here
     });
     it('can set the drywet value', function () {
       // write test here
     });
     it('can return the drywet value', function () {
       // write test here
     });
   })
 )}
```




