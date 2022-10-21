Page Item: Offline Installation
SLUG: getting-started-offline-installation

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
## Visual Studio 

PLACE VISUAL STUDIO CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET

[[collapse]]
## Visual Studio Code

PLACE VISUAL STUDIO CONTENT HERE TO ENTERED INTO THE KONTENT.AI-SPECIFIC ASSET