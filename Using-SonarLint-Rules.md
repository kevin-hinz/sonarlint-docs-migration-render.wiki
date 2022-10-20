Page Item: Rules
SLUG: using-sonarlint-rules

## HEADING 1

Lorum ipsum

## HEADING 2

Lorum ipsum

[[collapse]]
## Eclipse

PLACE ECLIPSE CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

[[collapse]]
## IntelliJ

PLACE INTELLIJ CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

[[collapse]]
## Visual Studio 

PLACE VISUAL STUDIO CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

- [C# rules](https://rules.sonarsource.com/csharp)
- [VB.NET rules](https://rules.sonarsource.com/vbnet)
- [JavaScript rules](https://rules.sonarsource.com/javascript)
- [TypeScript rules](https://rules.sonarsource.com/typescript)
- [C/C++ rules](https://rules.sonarsource.com/cpp)
- [Secrets detection rules](https://rules.sonarsource.com/secrets)

You will benefit from the following code analyzers: [SonarC#](https://redirect.sonarsource.com/plugins/csharp.html), [SonarVB](https://redirect.sonarsource.com/plugins/vbnet.html), [SonarCFamily for C/C++](https://redirect.sonarsource.com/plugins/cpp.html) and [SonarJS](https://redirect.sonarsource.com/plugins/javascript.html).

### Rule severities
The rule [severities](https://docs.microsoft.com/en-us/visualstudio/code-quality/use-roslyn-analyzers?view=vs-2019#rule-severity) defined by Visual Studio are different from the rule [severities](https://docs.sonarqube.org/latest/user-guide/issues/) defined by SonarQube/SonarCloud. The mapping from Sonar to VS severities is as follows:

| SonarQube/SonarCloud | Visual Studio |
|---------------|----------------------|
|Info | Info |
|Minor | Info |
|Major | Warning |
|Critical | Warning |
|Blocker | Warning |

By default Sonar `Critical` and `Blocker` issues are not mapped to Visual Studio `Error` as this would cause IDE builds to fail.
You can change that by enabling `Treat warnings as errors` in your project properties in Visual Studio.
If you are using Connected Mode, the rule severities defined in the Quality Profile will be used.

## Secrets detection

Starting with [v6.4](https://github.com/SonarSource/sonarlint-visualstudio/releases/tag/v6.4.0.47562), SonarLint for Visual Studio will detect and report hard-coded cloud secrets as issues.

[[images/Secrets/slvs_secrets_errorlist_v6_4.png|alt=Error list showing detected secrets]]

All types of text files are analysed, irrespective of the type of content (code, configuration, documentation etc). 
Analysis is triggered whenever a text file is opened or saved. 

Documentation for individual rules can be found on the [Rules website](https://rules.sonarsource.com/secrets).

### IDE-only
Secrets detection rules are only run in the IDE.

They do not appear in SonarQube/SonarCloud i.e. they can only be configured locally, and the secrets detection rules will not be run by the various Sonar scanners.


### Configuration
The rules can be enabled and disabled locally. It is not currently possible to suppress individual issues.
See the [rules configuration page](https://github.com/SonarSource/sonarlint-visualstudio/wiki/Choosing-which-C,-Cpp,-JavaScript,-TypeScript-or-Secrets-detection-rules-to-run-in-Standalone-mode) for more information.


[[collapse]]
## Visual Studio Code

PLACE VISUAL STUDIO CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET