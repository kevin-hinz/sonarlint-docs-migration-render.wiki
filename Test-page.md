> **Note**
>
> The SonarLint documentation has moved! 
> The content on this page has moved to a new home. Please see [this link](https://docs.sonarsource.com/sonarlint/)
> This wiki will no longer be updated.

> ℹ️ **Warning**
> The SonarLint documentation has moved! 🔵 🔘 ❇️ 
> The content on this page has moved to a new home. Please see [this link](https://docs.sonarsource.com/sonarlint/)
> This wiki will no longer be updated.

{% note %}

**Note:** The SonarLint documentation has moved! 
The content on this page has moved to a new home. Please see [this link](https://docs.sonarsource.com/sonarlint/)
This wiki will no longer be updated...

{% endnote %}

{% note %}

**Warning:** The SonarLint documentation has moved! 
The content on this page has moved to a new home. Please see [this link](https://docs.sonarsource.com/sonarlint/)
This wiki will no longer be updated...

{% endnote %}

{% note %}

**Danger:** The SonarLint documentation has moved! 
The content on this page has moved to a new home. Please see [this link](https://docs.sonarsource.com/sonarlint/)
This wiki will no longer be updated...

{% endnote %}

# Supported languages

| Language &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;  | IntelliJ IDEA & Android Studio  | CLion   | Rider   | (DataGrip, Php Storm, PyCharm, RubyMine, and WebStorm)  |
| :-------- | :-----: | :-----: | :-----: | :-----: |
| [C#](https://rules.sonarsource.com/csharp) |  |  | ✅ |  |
| [C++](https://rules.sonarsource.com/cpp) |  | ✅ |  |  |
| [CSS](https://rules.sonarsource.com/css) | ✅ |  | ✅ | ✅ |
| [Go](https://rules.sonarsource.com/go) |  |  |  | ✅ (GoLand) |
| [HTML](https://rules.sonarsource.com/html) | ✅ |  | ✅ | ✅ |
| [Java](https://rules.sonarsource.com/java) | ✅ |  |  |  |
| [JavaScript](https://rules.sonarsource.com/javascript) | ✅ |  | ✅ | ✅ |
| [Kotlin](https://rules.sonarsource.com/kotlin) | ✅ |  |  | ✅ |
| [PHP](https://rules.sonarsource.com/php) | ✅ |  |  | ✅ |
| [Python](https://rules.sonarsource.com/python) | ✅ |  |  | ✅ |
| [Ruby](https://rules.sonarsource.com/ruby) | ✅ |  |  | ✅ |
| [TypeScript](https://rules.sonarsource.com/typescript) | ✅ |  | ✅ | ✅ |
| [XML](https://rules.sonarsource.com/xml) | ✅ |  |  | ✅ |

In addition, SonarLint for IntelliJ supports the IaC domains for: 

| Language  | IntelliJ IDEA & Android Studio  | CLion   | Rider   | (DataGrip, Php Storm, PyCharm, RubyMine, and WebStorm)  |
| :-------- | :---: | :---: | :---: | :---: |
| [Cloud formation](https://rules.sonarsource.com/cloudformation)| ✅ |  |  |
| [Docker](https://rules.sonarsource.com/docker) | ✅ |  |  |
| [Kubernetes](https://rules.sonarsource.com/kubernetes)| ✅ |  |  |
| [Terraform](https://rules.sonarsource.com/terraform) | ✅ |  |  |





You can unlock Scala and Swift when using [Connected Mode with SonarQube or SonarCloud](Bind-to-SonarQube-or-SonarCloud).

For more details about languages and new features under consideration for the JetBrains family IDEs, you can refer to the [SonarLint roadmap](https://portal.productboard.com/sonarsource/4-sonarlint/tabs/8-under-consideration) where we list all of our coming soon and newly released features.


# First taste of SonarLint

Let's analyze a first source file and see what SonarLint can bring.

Copy paste this Java code snippet in a project. It contains a code smell because of duplicated methods:

```java
package org.mycompany;

class MyClass {
  private static final String CODE = "XXX";

  public String calculateCode() {
    doTheThing();
    return CODE;
  }

  public String getName() {
    doTheThing();
    return CODE;
  }

  private void doTheThing() {
    // do it
  }
}

```

If you open this Java file within the editor, you should see SonarLint reporting the issue by highlighting the text range.

You can hover on the highlight to get a short description of the issue. Clicking on the lightbulb that appears in the left margin will reveal a tooltip containing one or more options, including the option to open a detailed Sonar Rule Description.

# Sonar Rule Descriptions

Simply select an issue in the SonarLint view or choose SonarLint: Show rule description from the tooltip to open the Rule tab. Here you will find a brief explanation of the rule as well as Noncompliant and Compliant code samples.

[[insert IMAGE and/or GIF here]]

SonarLint for IntelliJ supports syntax highlighting. In addition, users are able to visualize a diff view for the non & compliant code sample which should help you fix your issue.
