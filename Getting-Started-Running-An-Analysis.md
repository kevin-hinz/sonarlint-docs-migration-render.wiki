Page Item: Running an Analysis

SLUG: getting-started-running-an-analysis

## Overview

COMMENT: an important feature that comes with standalone mode is that users can customize the ruleset to use (active/inactive rules, parameters).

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


[[collapse]]
## Define C# or VB.NET rules for local analysis

The SonarC# and SonarVB rules are implemented as [Roslyn VSIX analyzers](https://docs.microsoft.com/en-us/visualstudio/code-quality/install-roslyn-analyzers?view=vs-2019), and you can configure which rules are executed using the normal [ruleset](https://docs.microsoft.com/en-us/visualstudio/code-quality/use-roslyn-analyzers?view=vs-2019#rule-sets) mechanism in VS.

### How can I configure the rules C#/VB.NET rules to use?

SonarLint itself does not have any special behaviour in relation to configuring the set of Sonar C#/VB.NET to rules. The Sonar C# and VB.NET rules are implemented as Roslyn analyzers and use the standard Visual Studio features to enable and disable rules. 

For VS2015 and VS2017 this means [ruleset files](https://docs.microsoft.com/en-us/visualstudio/code-quality/using-rule-sets-to-group-code-analysis-rules?view=vs-2019). VS2019+ users can use [.editorconfig files](https://docs.microsoft.com/en-us/visualstudio/code-quality/use-roslyn-analyzers?view=vs-2019#set-rule-severity-in-an-editorconfig-file) instead.

The simplest approach is just to reference the ruleset directly from the project and check the ruleset file in to source control. This won't have any adverse impact on machines that don't have SonarLint installed; Visual Studio will load the ruleset file, but it won't have any impact on build or in the IDE because the analyzers are not available.

### How can I configure the C#/VB.NET rules to use without changing the project file or checking files in to source control?
 
There are a number of ways to achieve this, depending on the version of VS you are using. Some of the possible solutions are as listed below. There may be others - see the Microsoft documentation [Customize your build](https://docs.microsoft.com/en-us/visualstudio/msbuild/customize-your-build?view=vs-2019) for more ideas.

#### 1) Configure the rules in a .editorconfig file that is not under source control
The Visual Studio will search up the directory tree from the solution folder to locate a .editorconfig file. Create a .editorconfig file containing the required settings and drop it in a folder above the solution that is not under source control.
See [Set rule severity in an EditorConfig file](https://docs.microsoft.com/en-us/visualstudio/code-quality/use-roslyn-analyzers?view=vs-2019#set-rule-severity-in-an-editorconfig-file) in the Microsoft documentation for more information (setting a severity to "none" will disable a rule).

#### Limitations:
* this will only work in VS2019 or later
* it won't work if your solution already references a .editorconfig file

#### 2) Add a Directory.Build.props file that references the ruleset file
The [Directory.Build.props file](https://docs.microsoft.com/en-us/visualstudio/msbuild/customize-your-build?view=vs-2017) will automatically be imported by MSBuild (and by extension Visual Studio). The file can be in the project directory or any parent directory so it should be possible to put it in a folder above the project/solution that is not under source code control.

Example:
```
<!-- Sample Directory.Build.props content -->
<Project>
  <PropertyGroup>
    <CodeAnalysisRuleSet>$(MSBuildThisFileDirectory)Example.ruleset</CodeAnalysisRuleSet>
  </PropertyGroup>
</Project>
```

#### Limitations:
* this will only work on VS2017 or later.
* it won't work if your solution has a Directory.Build.props file checked in.
* it won't work if your solution already references a ruleset file.

#### 3) Conditionally reference the ruleset file from the project, but don't check the ruleset file in to source control. The ruleset can be placed anywhere on your machine.

Example:
```
<!-- Snippet to conditionally set the ruleset to file that might not exist on all dev machines -->
<PropertyGroup>
  <CodeAnalysisRuleset Condition="Exists('$(LocalAppData)\Example.ruleset')">$(LocalAppData)\Example.ruleset</CodeAnalysisRuleset>
</PropertyGroup>
```

#### Limitations:
* this does involve changing the project file(s), but only to add a single property.

#### 4) Drop a `props` file that imports the ruleset file into the MSBuild ImportBefore folders
Project files that use the standard Microsoft build targets will automatically import any targets files that are exist in a well-known location. You can use this feature to conditionally import a ruleset.

This is similar to option (2) above but works with all versions of MSBuild.

Example:
```
<?xml version="1.0" encoding="utf-8"?>
<!-- Example props file to drop in %LocalAppData%\Microsoft\MSBuild\[VERSION]\Microsoft.Common.targets\ImportBefore -->
<Project xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <PropertyGroup>
    <CodeAnalysisRuleset Condition="Exists('$(LocalAppData)\Example.ruleset')">$(LocalAppData)\Example.ruleset</CodeAnalysisRuleset>
  </PropertyGroup>
</Project>
```

Notes:
* the location of the `ImportBefore` folder varies depending on the version of MSBuild, based on the following standard pattern:
`%LocalAppData%\Microsoft\MSBuild\[VERSION]\Microsoft.Common.targets\ImportBefore`.
The `[VERSION]` values for MSBuild 14 and 15 are `14.0` and `15.0` respectively. MSBuild 16 and latter use `Current`.
* the `ImportBefore` folder does not exist by default so you might have to create it.

#### Limitations:
* it won't work if your project already references a ruleset file.
* the location of the ImportBefore folder varies according to the version of MSBuild, so if you are using multiple versions of Visual Studio you will need to drop the same file in multiple locations.
_______

[[collapse]]
## Define C, C++, JS, TS or secrets detection rules for local analysis

See [Choosing which C, C++, JavaScript, TypeScript or Secrets detection rules to run in Standalone mode](https://github.com/SonarSource/sonarlint-visualstudio/wiki/Choosing-which-C,-Cpp,-JavaScript,-TypeScript-or-Secrets-detection-rules-to-run-in-Standalone-mode)

In standalone mode, it is possible to enable or disable rules, configure rule parameters, and change the reported rule severity.
However, not all options are supported for all languages. See the table below for more information:

| Language | From version | Enable/disable | Change severity | Configure rule parameters |
|-|-|-|-|-|
| C | 4.13 | Supported | Supported | Supported |
| C++ | 4.13 | Supported | Supported | Supported |
| JavaScript | 4.35 | Supported | Not supported. See [#2399](https://github.com/SonarSource/sonarlint-visualstudio/issues/2399). | Not supported. See [#2400](https://github.com/SonarSource/sonarlint-visualstudio/issues/2400). |
| TypeScript | 4.35 | Supported | Not supported. See [#2399](https://github.com/SonarSource/sonarlint-visualstudio/issues/2399). | Not supported. See [#2400](https://github.com/SonarSource/sonarlint-visualstudio/issues/2400). |
| Secrets detection | 6.4 | Supported | Not Supported | Not applicable |


## Disabling a rule
To disable a rule, select an instance of the rule in the Error List and click the `Disable SonarLint rule` command on the context menu:

[[images/SLVS_ErrorList_DisableCFamily_v4_13.png|alt=Disable SonarLint rule menu command]]

You can view and change the current rule settings by clicking the "Edit rules settings" on the SonarLint `Tools`, `Options` page:

[[images/SLVS_ToolsOptions_Edit_Rules_v4_35.png|alt=Edit rules settings button on the SonarLint Tools Option page.]]

When the rule settings are changed (either by using the `Disable SonarLint rule` command or by directly editing and saving the settings.json file), SonarLint will automatically re-analyse all open documents.

The SonarLint Output window tab contains text output describing the processing that has taken place e.g.:

[[images/SLVS_ReanalysisOutputWindow_v4_13.png|alt=SonarLint output window example text]]

### settings.json file format and location
The `settings.json` file is stored in user's roaming profile `%APPDATA%\SonarLint for Visual Studio`. It applies to all supported versions of Visual Studio. If the machine is domain-joined, then the settings file will be automatically copied to any other machine in the domain that the user logs on to.

The format of the settings file is as follows:
```
{
  "sonarlint.rules": {
    "c:S1135": {
      "level": "On",
      "severity": "Info"
    },
    "cpp:S1199": {
      "level": "Off",
      "severity": "Minor"
    },
    "cpp:SingleGotoOrBreakPerIteration": {
      "level": "On",
      "parameters": {
        "maxNumberOfTerminationStatements": "1"
      },
      "severity": "Major"
    },
    "javascript:S1135": {
      "level": "Off"
    },
    "typescript:S1854": {
      "level": "On"
    }
  }
}
```


The format of the rule key in the file is `[c|cpp|javascript|typescript]:[rule id]`. The full list of rules is available at https://rules.sonarsource.com/.

Valid severity values are `Blocker`, `Critical`, `Major`, `Minor` and `Info`. Changing the severity of a rule only affects the label in the `Category` column in the Error List.

If the settings file does not contain an entry for a rule then the default setting for the rule in the SonarWay Quality Profile will be used.

**Note:** if the solution is in [Connected Mode](https://github.com/SonarSource/sonarlint-visualstudio/wiki/Connected-Mode) then the settings file is ignored. Connected Mode is not currently for JavaScript or TypeScript - see [#770](https://github.com/SonarSource/sonarlint-visualstudio/issues/770). It is also not available for Secrets detection rules, which are only run in the IDE and so cannot be configured on the server.
________________________________________________________________________

[[collapse]]
# Connected Mode for C# and VB projects

## What configuration does SLVS add to my C#/VB.NET projects when binding to a SonarQube/SonarCloud server?

When binding to SonarQube/SonarCloud, SLVS generates configuration files that are needed for Sonar C# and Sonar VB.NET analyzers. 
The following configuration files are generated for each language:
* a `.ruleset` file that contains the rules configuration corresponding to the Quality Profile (See the Microsoft documentation for [Rule sets](https://docs.microsoft.com/en-us/visualstudio/code-quality/using-rule-sets-to-group-code-analysis-rules?view=vs-2019))
* a `SonarLint.xml` file which contains the rules parameters for Sonar C# and Sonar VB.NET analyzers.

The configuration files are located under the `.sonarlint` folder in your solution directory.

Each non-test project under your solution needs to reference all of these files in order to be considered as “correctly bound”. If one of the configuration files is not referenced, the project is considered as unbound and SLVS will prompt you to bind it.

### How does SLVS recognize that the configuration files are referenced?

The generated ruleset is specified in the `CodeAnalysisRuleSet` property e.g.
```
<PropertyGroup>
  <CodeAnalysisRuleSet>path-to-generated-ruleset.ruleset</CodeAnalysisRuleSet>
</PropertyGroup>
```

The `SonarLint.xml` file is referenced as an `AdditionalFiles` item e.g.
```
<ItemGroup>
  <AdditionalFiles Include="..\.sonarlint\{language}\SonarLint.xml" />
</ItemGroup>
```


## What happens when SLVS binds my C# / VB.NET projects?

If SLVS recognizes that the project does not reference the generated `.ruleset` file, SLVS will reference it using the following logic:

If the project has no `CodeAnalysisRuleSet` properties, SLVS will create one and point to the generated `.ruleset` file. So your project will look like this:
```
<PropertyGroup>
  <CodeAnalysisRuleSet>path-to-generated-ruleset.ruleset</CodeAnalysisRuleSet>
</PropertyGroup>
```
If the project has a `CodeAnalysisRuleSet` property that points to a `.ruleset` file that is located under the project’s directory, SLVS will amend that ruleset to reference the generated `.ruleset` file. So your project’s ruleset file will look like this:
```
<?xml version="1.0" encoding="utf-8"?>
<RuleSet Name="My ruleset" Description="test" ToolsVersion="16.0">
  <Include Path="path-to-generated-ruleset.ruleset" Action="Default" />
  ...
```
 If the project has a `CodeAnalysisRuleSet` property that points to a `.ruleset` file that is not located under the project’s directory, SLVS will create a new `.ruleset` file and place it under your project’s directory. The new ruleset file references your previous ruleset and Sonar’s generated `.ruleset` file. So the new ruleset file will look like this:
```
<?xml version="1.0" encoding="utf-8"?>
<RuleSet Name="SonarQube - Sonar way" ToolsVersion="14.0">
  <Include Path="path-to-generated-ruleset.ruleset" Action="Default" />
  <Include Path="path-to-your-other-ruleset.ruleset" Action="Default" />
</RuleSet>
``` 

## Can I customize how my projects are configured?

Yes. The initial binding described above will correctly configure your projects, but you are free to modify this using the standard capabilities of MSBuild e.g. using a `Directory.Build.props` file, or putting the references in a common targets file that is included in the appropriate projects.

FYI the SonarLint for Visual Studio solution in this repo uses a `Directory.Build.props` file ([see here](https://github.com/SonarSource/sonarlint-visualstudio/blob/master/Directory.Build.props#L3)). It does not contain any project-level rulesets or settings.

See [our documentation](https://github.com/SonarSource/sonarlint-visualstudio/wiki/Choosing-which-C%23-or-VB.NET-rules-to-run-in-Standalone-mode) on how to configure a reference to project rulesets, and [Microsoft’s documentation](https://docs.microsoft.com/en-us/visualstudio/msbuild/customize-your-build?view=vs-2019) for customizing your build.
________________________________________________________________________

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
________________________________________________________________________

[[collapse]]
<details>
<summary>Generating Compilation Database Using Open Source Wrappers</summary>
<p>

Many open-source projects can help in generating a compilation database. For example:
*  [Bear](https://github.com/rizsotto/Bear)
*  [Bazel compile commands extractor](https://github.com/hedronvision/bazel-compile-commands-extractor)

</p>
</details>
________________________________________________________________________

[[collapse]]
<details>
<summary>Generating Compilation Database Using a Custom Script</summary>
<p>

A compilation database is just a JSON file that describes how to compile a project. If none of the previous approaches is feasible, for example, in the case of an internal build system, writing a script that generates a compilation database that describes how source files are supposed to be compiled can be the last resort.

</p>
</details>
________________________________________________________________________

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
________________________________________________________________________

[[collapse]]
<details>
<summary>Supported Language Standards</summary>
<p>

* C standards: C89, C99, C11, C18
* C++ standards: C++03, C++11, C++14, C++17, and C++20 standards
* GNU extensions

</p>
</details>
________________________________________________________________________

[[collapse]]
<details>
<summary>Supported Runtime Environments</summary>
<p>

* Microsoft Windows on x86-64
* Linux on x86-64
* macOS with version 10.14.3 and later on x86-64

</p>
</details>
________________________________________________________________________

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
________________________________________________________________________

[[collapse]]
<details>
<summary>2. Make Sure that the Compilation Database is Credible</summary>
<p>

* Make sure that the compilation database is up to date: It doesn't contain outdated commands or points to files that no longer exist.
* Make sure that the compilation database contains the actual compilation commands. This can be done by running the `commands` inside the `compile_commands.json` and verifying that they succeed.
* Make sure that the VS Code environment has the environment variables required to build the project

</p>
</details>
________________________________________________________________________

[[collapse]]
<details>
<summary>3. Enable the Rule `S2260`</summary>
<p>

In case of obvious false positives in the raised issues, Enable the `cpp:S2260`/`c:S2260` rule and check if it raises issues on the culprit file. 
This rule indicates that the analyzer failed to parse part of the code and might give hints or indicate a configuration problem. Follow the description of the rule if it raises issues. If not move to the step in troubleshooting.

</p>
</details>
________________________________________________________________________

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
________________________________________________________________________