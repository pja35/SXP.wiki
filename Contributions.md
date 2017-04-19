# How can I contribute?

To contribute to **SXP**, please refer to the following rules.

## First steps on Github

Before any contribution, you have to:

* Set up Git: [Explanations are here]( https://help.github.com/articles/set-up-git/ )
* Fork **SXP** repository and keep it synced: [Explanations are here]( https://help.github.com/articles/fork-a-repo/ )
* Create a Travis account on [travis.org]( https://travis-ci.org ):
  * Sign in by using the "Sign in with GitHub" functionality.
  * Add a Repository ("My Repositories -> +")
  * Select your fork of SXP.

By now, every time you push a new commit on your fork master branch, the tests are automatically launched by travis.org and the result (pass or failed) is indicated directly into your GitHub repository with a little cross (red or green) associated to your commit.

## Create an Issue

For creating an issue please refer to the GitHub [issue guide]( https://guides.github.com/features/issues/).
We use them to track bugs. If you correct a bug, test it, see below, comment, and close the issue.
Feature requests are in the [[TODOs]] page.

## Work workflow

1. During your work, keep in mind that the master branch should always be deployable. It means that every new development has to be started in a new branch.
2. **Every new class should be associated with its corresponding unit test class**. That means that for every new class *Foo.java* you add in the main packages as *SXP/src/main/java/.../Foo.java*, you should add a unit test named *SXP/src/test/java/.../FooTest.java* in the corresponding test package.
3. For writing a junit test class please refer to the junit tests already written in the project and use the same logics. Some important rules have to be followed:
   * Test the exceptions with the junit rule `@Rule public ExpectedException exception = ExpectedException.none();` (see *src/test/java/model/entity/ElGamalKeyTest.java* for example).
   * Use the org.apache.log4j.Logger for logging debug, info, errors messages. Be sure you use the right class for the Logger declaration : `private final static Logger log = LogManager.getLogger(CurrentTestClass.class);`. *CurrentTestClass* should be the test class you are writing.
   * Always use random generated inputs. You can use the *src/test/java/util/TestInputGenerator.java* class for generating random inputs. Feel free to add methods in this class if you need more generators but do log every data created.
   * Do tests the annotations (see *src/test/java/model/entity/ItemTest.java* for example).
   * See [[Tests]] page.
4. **All public API added has to be properly commented**. See [javadoc guideline](javadoc-guidelines)
5. Before merging your development branch with the master branch, you have to launch `./gradlew test` and be sure that:
    * All tests passed successfully (you can see the test results in *build/reports/tests/index.html*).
    * The total test coverage is more than 80% (you can see the scores in *build/reports/jacoco/test/html/index.html*).
6. Merge your branch with master (see [Git helper]( Git-helper )).
7. Push your master branch to GitHub and make sure the continuous integration passed the tests successfully.
8. If the tests failed on travis, read the log on travis.org, do some corrections and re-push the master.
   
## Logging

Every exceptions that are caught must be logged thanks to the `controller.tools.LoggerUtilities.logStackTrace(Exception e)` static function. The function does return the stacktrace within a string that you can rethrow if needed.
   
   


