Page Item: Offline Installation
SLUG: getting-started-offline-installation

## HEADING 1

Lorum ipsum

## HEADING 2

Lorum ipsum

[[collapse]]
# Eclipse

PLACE ECLIPSE CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

For offline installation and older versions see the update site archive at https://binaries.sonarsource.com/SonarLint-for-Eclipse/releases/

## Offline installation using the Eclipse _Install New Software_ wizard

If you can't perform an online installation, you can use a SonarLint repository archive.

1. Manually download the latest archive (.zip) of the SonarLint repository from https://binaries.sonarsource.com/?prefix=SonarLint-for-Eclipse/releases/

2. Open _Install New Software_

[[images/install/open_install_new_software_wizard.png|alt=Install new software]]

3. Click on the _Add..._ button to add a new repository. Click on the _Archive..._ button to select the zip file you have downloaded. Give the repository a meaningful name.

[[images/install/add_software_site.png|alt=Add Update Site]]
[[images/install/add_software_site_archive.png|alt=Add Update Site Archive]]

4. Select the just added repository, and tick the _SonarLint for Eclipse_ feature

[[images/install/p2_install_offline.png|alt=Select feature offline]]

5. Review the features about to be installed, and click _Finish_

[[images/install/p2_install_confirm.png|alt=Confirm feature]]

6. When requested, restart you IDE

[[WARNINGBOX]] 
When using this method, you will *not* be notified for new updates of SonarLint.

[[collapse]]
# IntelliJ

PLACE INTELLIJ CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

In case you want to install SonarLint offline, you need to first get access to the plugin zip file.

You can download official versions on the marketplace, or sometimes an ad-hoc version can be built mainly for debugging purposes when a user reports a bug on our community forum.

To install the zip, you can go to `File` > `Settings` > `Plugins`, click on the wheel at the right, then `Install Plugin from Disk...`


   ![Offline Install](images/getting-started/install_offline.png "Offline Install")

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

[[collapse]]
# Visual Studio 

PLACE VISUAL STUDIO CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

[[collapse]]
# Visual Studio Code

PLACE VISUAL STUDIO CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

In case you want to install SonarLint offline, you need to first get access to SonarLint's VSIX file.

You can download official versions on the Marketplace, or sometimes an ad-hoc version can be built mainly for debugging purposes when a user reports a bug on the Sonar Community forum.

To install the extension, use the dedicated command `Extensions: Install from VSIX...` in the palette. Select the VSIX file in the explorer and install it.

   ![Install Command](images/getting_started/install_command.png "Install Command")