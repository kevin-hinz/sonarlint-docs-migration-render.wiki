Page Item: Running an Analysis

SLUG: getting-started-running-an-analysis

## HEADING 1

Lorum ipsum

## HEADING 2

Lorum ipsum

[[tabbed]]
# Eclipse

PLACE ECLIPSE CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

[[tabbed]]
# IntelliJ

PLACE INTELLIJ CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

[[tabbed]]
# Visual Studio 

PLACE VISUAL STUDIO CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

## C and C++ Analysis

### Supported project types

#### 1. vcxproj projects
SonarLint can analyse _.vcxproj_ projects that use the standard Visual Studio compilation tools.
Projects that use third-party tools (such as Unity projects) are not supported.

#### 2. CMake projects - supported in v4.38+
Visual Studio 2017 and later support opening CMake projects in the IDE (see the [Microsoft documents](https://docs.microsoft.com/en-us/cpp/build/cmake-projects-in-visual-studio?view=msvc-160) for more information).

Starting with v4.38, SonarLint can analyse a subset of CMake project types that meet the following requirements:
* Visual Studio 2017 Update 3 or later is used
* Visual Studio is configured to use the Ninja generator (the default), and
* the _CMakeLists.txt_ file contains the following command: `set(CMAKE_EXPORT_COMPILE_COMMANDS ON)`.

See the [Getting Started with analyzing CMake projects in Visual Studio](https://github.com/SonarSource/sonarlint-visualstudio/wiki/Getting-Started-with-analyzing-CMake-projects-in-Visual-Studio) for more information.

### Triggering analysis

C/C++ analysis is triggered when a file is opened or saved. Any existing issues for the document will immediately be removed from the _Error List_. 
New issues will be added to the _Error List_ incrementally as they are detected.

The status bar will be updated to show the file is being analysed...

[[images/CFamily/CFamily_statusbar_inprogress_v4_23.png|alt=Screenshot of status bar showing analysis is in progress]]

... and again when analysis has finished:

[[images/CFamily/CFamily_statusbar_finished_v4_23.png|alt=Screenshot of status bar showing analysis has finished]]

Additional detailed information will be shown in the SonarLint pane of the _Output Window_.

_Note: SonarLint only displays status information in the status bar, as shown in the the above screen shots. Some versions of Visual Studio provide other C++ analysis rules from Microsoft that display progress information in the background tasks pop-up window. These messages do not relate to SonarLint analysis. See [here](https://docs.microsoft.com/en-us/cpp/code-quality/code-analysis-for-c-cpp-overview?view=vs-2019) or more information on the Microsoft C++ rules._

### C/C++ analysis performance

SonarLint has [450+ rules](https://rules.sonarsource.com/cpp) for C++ and [280+ rules](https://rules.sonarsource.com/c) for C. Most run very quickly and will return issues in under a second. However, some of the more advanced rules that involve semantic analysis can take more than ten seconds to run.

Analysis is performed in the background in a separate process. It should not have a noticeable impact on the user experience in Visual Studio.
If the analysis is taking too long for a particular file then the analysis process will be terminated. If an analysis is being re-triggered (e.g. via a re-save of the file), the previous analysis will be cancelled and a new analysis will start.

Prior to v4.22, issues were only displayed in the Error List after all rules had finished processing. As of v4.23, issues are displayed in the _Error List_ as soon as they are available. This means that most issues will appear within a few seconds. However, the status bar may still continue to display the `analyzing xxx.cpp` message for some time until all of the rules have finished processing.


### Analysis timeout
By default, an analysis that has not completed within one minute will be stopped and a message logged in the _Output Window_.
We expect such timeouts to be very rare, and probably indicates a problem in one of our analysis rules. If you do encounter timeouts when analysing files, please open an issue in the _SonarLint_ section of the [Community Forum](https://community.sonarsource.com/c/help/sl/11) and tag it with `cfamily`.


[[tabbed]]
# Visual Studio Code

PLACE VISUAL STUDIO CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

## Header 1
Lorum ipsum

## Analyze C and C++ code

**NOTE** THAT THIS SECTION HAS COLLAPABLE ASSETS WHICH SHOULD BE USED

### Prerequisite

To analyze C and C++ code, you need to _Generate a compilation database_ and be on one of the _supported enviroments_ as is described below- 

### Generate a Compilation Database

[Compilation Database](https://clang.llvm.org/docs/JSONCompilationDatabase.html) is a JSON file format introduced by the LLVM project.
It contains the compile commands used to build a project.

[[collapse]]
<details>
<summary>Generating Compilation Database Using the Build System</summary>
<p>

Many build systems support the automatic generation of compilation databases. For example:
* CMake by simply setting this option `CMAKE_EXPORT_COMPILE_COMMANDS`
* VS Code [Makefile Tools](https://devblogs.microsoft.com/cppblog/makefile-tools-december-2021-update-problem-matchers-and-compilation-database-generation/) extension
* Ninja by setting the `compdb` flag
* Xcode through `xcpretty`
* Clang using the -MJ option. Note that this will generate a compilation database entry by input. The merge of all entries can be done through something like `sed -e '1s/^/[\'$'\n''/' -e '$s/,$/\'$'\n'']/' *.o.json > compile_commands.json`

When different choices are available, generating a compilation database through the build system should be preferred.

</p>
</details>
_____

[[collapse]]
<details>
<summary>Generating Compilation Database Using Open Source Wrappers</summary>
<p>

Many open-source projects can help in generating a compilation database. For example:
*  [Bear](https://github.com/rizsotto/Bear)
*  [Bazel compile commands extractor](https://github.com/hedronvision/bazel-compile-commands-extractor)

</p>
</details>
_____

[[collapse]]
<details>
<summary>Generating Compilation Database Using a Custom Script</summary>
<p>

A compilation database is just a JSON file that describes how to compile a project. If none of the previous approaches is feasible, for example, in the case of an internal build system, writing a script that generates a compilation database that describes how source files are supposed to be compiled can be the last resort.

</p>
</details>
_____

[[collapse]]
<details>
<summary>Best Practices</summary>
<p>

* Make sure that the compilation database contains the actual compile commands. This can be checked by running the compilation commands inside the `compile_commands.json` and verifying that they succeed
* Make sure that the compilation database is up to date. It should be refreshed as part of the development cycle
* If the build system uses environment variables, make sure that they are set in the VS Code environment
* The compilation database should not contain header files entries. We use internal heuristics to analyze header files
</p>
</details>

### Supported Environments

[[collapse]]
<details>
<summary>Supported Compilers</summary>
<p>

* Any version of Clang, GCC, and Microsoft C/C++ compilers
* Any version of Intel compiler for Linux and macOS
* ARM5 and ARM6 compilers
* IAR compilers for ARM, Atmel AVR32, Atmel AVR, Renesas H8, Renesas RL78, Renesas RX, Renesas V850, Texas Instruments MSP430, and 8051
* QNX compilers
* Texas Instruments compilers on Windows and macOS for ARM, C2000, C6000, C7000, MSP430, and PRU
* Wind River Diab and GCC compilers
* Compilers based wholly on GCC, including, for instance, Linaro GCC, are also supported
</p>
</details>
_____

[[collapse]]
<details>
<summary>Supported Language Standards</summary>
<p>

* C standards: C89, C99, C11, C18
* C++ standards: C++03, C++11, C++14, C++17, and C++20 standards
* GNU extensions

</p>
</details>
_____

[[collapse]]
<details>
<summary>Supported Runtime Environments</summary>
<p>

* Microsoft Windows on x86-64
* Linux on x86-64
* macOS with version 10.14.3 and later on x86-64

</p>
</details>
_____

### Activating C and C++ Analysis

The analysis can be activated by simply pointing to a compilation database that describes the project to be analyzed. This can be done through a notification that pops up when a folder that contains a file named `compile_commands.json` is opened, or through the SonarLint embedded action that lists all compilation database files in the folder, or by manually assigning the `sonarlint.pathToCompileCommands` option in the settings to the full path of the compilation database.

Note that the SonarLint embedded action can be used to switch the active compilation database. 

### Troubleshooting C and C++ Analysis

In case the analysis is not working or obvious false positives are raised, here are the recommended actions in order:

[[collapse]]
<details>
<summary>1. Investigate the Logs</summary>
<p>

First, enable SonarLint `Analyzer Logs` and look if there is any error or failures that indicate what went wrong.
If there is no obvious sign in the logs, enable `Verbose Logs` and check again.

</p>
</details>
_____

[[collapse]]
<details>
<summary>2. Make Sure that the Compilation Database is Credible</summary>
<p>

* Make sure that the compilation database is up to date: It doesn't contain outdated commands or points to files that no longer exist.
* Make sure that the compilation database contains the actual compilation commands. This can be done by running the `commands` inside the `compile_commands.json` and verifying that they succeed.
* Make sure that the VS Code environment has the environment variables required to build the project

</p>
</details>
_____

[[collapse]]
<details>
<summary>3. Enable the Rule `S2260`</summary>
<p>

In case of obvious false positives in the raised issues, Enable the `cpp:S2260`/`c:S2260` rule and check if it raises issues on the culprit file. 
This rule indicates that the analyzer failed to parse part of the code and might give hints or indicate a configuration problem. Follow the description of the rule if it raises issues. If not move to the step in troubleshooting.

</p>
</details>
_____

[[collapse]]
<details>
<summary> 4. Generate the CFamily reproducer File and Report the Issue</summary>
<p>

When non of the previous suggestions help solve the issue, please report the faced problem on the [Sonar Community](https://community.sonarsource.com/) to help.

In case of a false positive or an analysis failure, we need the CFamily reproducer file to investigate the issue. To generate the reproducer file, add the following analyzer option to the `settings.json`:

` "sonarlint.analyzerProperties": {"sonar.cfamily.reproducer" : "C:\\replace\\by\\path\\to\\file.cpp"}`

`sonar.cfamily.reproducer` should point to the source or header file on which you face the issue. After setting that option, trigger the analysis on the culprit file. You should see in the logs that a file name `sonar-cfamily.reproducer` is generated in a temporary directory. Upload that file in your community report or ask us to share it privately if it contains sensitive information.

</p>
</details>
_____