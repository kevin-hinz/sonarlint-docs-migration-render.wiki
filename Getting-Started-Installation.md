Page Item: Installation

SLUG: getting-started-installation

Installing SonarLint is most easily accomplished from your IDE's marketplace. Select the tab below corresponding to your IDE:

[[tabbed]]
# Eclipse

PLACE ECLIPSE CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

You can find the SonarLint for Eclipse IDE extension directly on the [Eclipse Marketplace](https://marketplace.eclipse.org/content/sonarlint). 

CONSIDER PLACEMENT: SonarLint can optionally be [connected](Connected-Mode) to [SonarQube](https://www.sonarqube.org/) or [SonarCloud](https://sonarcloud.io/) to provide additional features.

## Quick Installation

SonarLint for Eclipse is a plugin that can be installed in most Eclipse based IDEs (including Spring Tool Suite, PyDev, ...)

1.  In your Eclipse based IDE, open the Marketplace client

[[images/install/open_marketplace_client.png|alt=Open Marketplace Client]]

2. Search for SonarLint, and click _Install_

[[images/install/marketplace_install.png|alt=Install from Marketplace]]

3. Restart your IDE

For more installation methods, look for the advanced [installation](Installation) documentation.

[[INFOBOX]] 
By using this method, you will be automatically notified of new updates of SonarLint (assuming you have allowed Eclipse to check for updates).

## Online installation using the Eclipse _Install New Software_ wizard

**NOTE**: THIS HEADER SHOULD BE RENAMED TO REFLECT THE NATURE OF THE "ADVANCED" INSTALLATION METHOD.

[Official Eclipse documentation](https://help.eclipse.org/?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-124.htm)

If you can't use the Eclipse Marketplace client, you can still use directly the SonarLint update site.

1. Open _Install New Software_

[[images/install/open_install_new_software_wizard.png|alt=Install new software]]

2. Click on the _Add..._ button to add a new repository pointing to https://eclipse-uc.sonarlint.org. Give the repository a meaningful name.<br>Don't worry if you can't open this URL in your web browser, Eclipse will automatically look for files [compositeContent.xml](https://eclipse-uc.sonarlint.org/compositeContent.xml) and [compositeArtifacts.xml](https://eclipse-uc.sonarlint.org/compositeArtifacts.xml)

[[images/install/add_software_site.png|alt=Add Update Site]]
[[images/install/add_software_site_online.png|alt=Add Update Site Online]]

3. Select the just added _SonarLint_ repository, and tick the _SonarLint for Eclipse_ feature

[[images/install/p2_install_online.png|alt=Select feature online]]

4. Review the features about to be installed, and click _Finish_

[[images/install/p2_install_confirm.png|alt=Confirm feature]]

5. When requested, restart you IDE

:information_source: By using this method, you will be automatically notified of new updates of SonarLint (assuming you have allowed Eclipse to check for updates).

## First taste of SonarLint

Now that you have SonarLint installed, open or create a new project containing source files in a programming language SonarLint can analyze out of the box: Java, PHP, Python, JavaScript or HTML.

For example in Java, you can copy paste this code snippet, with a typical bug when copy/pasting `for` loops:

```java
package org.mycompany;

import java.util.logging.Level;
import java.util.logging.Logger;

public class Main {

  private static final Logger LOGGER = Logger.getLogger(Main.class.getName());

  public static void main(String[] args) {
    for (int left = 0; left < 10; left++) {
      for (int right = 0; right < 10; left++) {
        LOGGER.log(Level.INFO, "Pair: ({0},{1})", new Object[] {left, right});
      }
    }
  }

}
```

If you open this Java file within the Eclipse Java editor, you should see SonarLint reporting the issue:

[[images/analysis/first_time_analysis.png|alt=First time analysis]]

To get more details about the issue, you can simply hover on the issue location, and a popup will display the issue message:

[[images/analysis/sonarlint_java_problem_hover.png|alt=Hover]]

There is also the possibility to use the SonarLint `On-The-Fly` view to display the list of issues found by SonarLint. Simply open the view from the menu Windows -> Show View -> Other...

[[images/views/open_on_the_fly_view.png|alt=Open On-The-Fly view]]
[[images/views/on_the_fly_view.png|alt=On-The-Fly view]]

[[tabbed]]
# IntelliJ

PLACE INTELLIJ CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

You can install SonarLint from the [JetBrains Plugin Repository](https://plugins.jetbrains.com/plugin/7973-sonarlint), directly available in the IDE preferences.

SEE THE REQUIREMENTS PAGE FOR UP TO DATE DETAILS.

[Search the marketplace](https://plugins.jetbrains.com/search?products=androidstudio&products=appcode&products=clion&products=dataspell&products=dbe&products=go&products=idea&products=idea_ce&products=idea_edu&products=mps&products=phpstorm&products=pycharm&products=pycharm_ce&products=pycharm_edu&products=rider&products=ruby&products=webstorm&search=sonarlint) from the IntelliJ IDE.

Go to **File** > **Settings**:

   ![File Settings](images/getting-started/file_settings_menu.png "File Settings")

Then select the **Plugins** > **Marketplace** tab:

   ![Install SonarLint](images/getting-started/install_sonarlint.png "Install SonarLint")

Then click **OK** and restart the IDE to finalize the installation.

You can now enjoy SonarLint!

## First taste of SonarLint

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

You can hover on the highlight to get a short description of the issue.

If you want to read a more detailed explanation of the issue, we provide context actions. One of them will open the detailed rule description.

[[tabbed]]
# Visual Studio 

PLACE VISUAL STUDIO CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

You can get it directly from the VS Marketplace and it will then detect new bugs and quality issues as you code (for C#, VB.NET, JavaScript, TypeScript, C and C++).



[[tabbed]]
# Visual Studio Code

PLACE VISUAL STUDIO CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

The easiest way to install the SonarLint extension is to search the Visual Studio Code Marketplace, directly from the IDE. 

Select the **Extensions** icon in the Activity Bar and search for `SonarLint`:

   ![Extensions Tab](images/getting_started/extensions_tab.png "Extensions Tab")

Next, select **Install**. SonarLint should start right away after the installation is complete.

You can now enjoy SonarLint!

## How it works

Simply open any source file, start coding, and you will start seeing issues reported by SonarLint. Issues are highlighted in your code, and also listed in the 'Problems' panel.

![sonarlint on-the-fly](images/sonarlint-vscode.gif)

You can access the detailed rule description directly from your editor, using the provided contextual menu.

![rule description](images/sonarlint-rule-description.gif)