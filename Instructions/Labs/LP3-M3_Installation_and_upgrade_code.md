---
lab:
  title: 'LP3 M3: Implement installation and upgrade code in an extension'
  module: 'Learning Path 3, Module 3: Develop codeunits in Business Central'
  description: In this assignment, you will create an installation codeunit and an upgrade codeunit.
  duration: 30 minutes
  level: 300
  islab: true
---

LP3 M3: Implement installation and upgrade code in an extension
===============================================================

Overview
--------

In this assignment, you will create an installation codeunit and an upgrade codeunit.

The installation codeunit is responsible for populating the SalesPerson/Purchaser table with salespeople. Meanwhile, the upgrade codeunit will take charge of modifying the code field of these newly added salespeople, specifically by substituting underscores with spaces.

High Level Tasks
----------------

Complete the following tasks:

1.  Create a new app: **LP3 M3 InstallationUpgradeCode**

2.  Create an Installation Codeunit

3.  Test the installation code

4.  Create an Upgrade Codeunit

5.  Test the Upgrade code

Detailed Steps
--------------

### Create a new app: LP3 M3 InstallationUpgradeCode

To create a new app: LP3 M3 InstallationUpgradeCode, follow these steps:

1.  Press the **Alt+A**, **Alt+L** shortcut keys to trigger the **AL Go!** command, and then choose a path to a new empty folder and the version to run.

2.  Use **LP3 M3 InstallationUpgradeCode** as the name of the project.

3.  In the **launch.json** file, make sure the **EnvironmentName** parameter exactly matches the name of your sandbox.

4.  In the Command Palette, select **AL: Download Symbols**.

5.  If there are any errors, then update your **launch.json** file and download symbols again.

6.  Delete the **HelloWorld.al** file.

7.  Create a new folder named: **src**.

8.  Update the ID range in the app manifest **app.json**, with id range 50200 to 50249.

### Create an Installation Codeunit

To create an Installation Codeunit, follow these steps:

1.  Create a new .al file in the src folder.

2.  Name the file **Installation.Codeunit.al**.

3.  Add the following code in the Installation.Codeunit.al file:

    ```al
    codeunit 50200 Installation
    {
        Subtype = Install;

        trigger OnInstallAppPerCompany()
        var
            myAppInfo: ModuleInfo;
        begin
            NavApp.GetCurrentModuleInfo(myAppInfo);
            if myAppInfo.DataVersion = Version.Create(0, 0, 0, 0) then
                HandleFreshInstall()
            else
                HandleReinstall();
        end;

        local procedure HandleFreshInstall()
        begin
            CreateSalespeople();
        end;

        local procedure HandleReinstall()
        begin
        end;

        local procedure CreateSalespeople()
        var
            SalespersonPurchaser: Record "Salesperson/Purchaser";
            Counter: Integer;
            SalespersonCode: Code[20];
        begin
            for Counter := 1 to 5 do begin
                Clear(SalespersonPurchaser);
                SalespersonCode := 'SP_' + Format(Counter);
                if not SalespersonPurchaser.Get(SalespersonCode) then begin
                    SalespersonPurchaser.Code := SalespersonCode;
                    SalespersonPurchaser.Name := 'Salesperson ' + Format(Counter);
                    SalespersonPurchaser.Insert(true);
                end;
            end;
        end;
    }
    ```

### Test the installation code

To test the installation code, follow these steps:

1.  In Visual Studio Code, use the Ctrl+F5 shortcut, or the Command Palette, to publish your app.

2.  Business Central now opens.

3.  Open the **Salespeople/Purchasers** page.

4.  The 5 salespeople should be in the list and their codes start with **SP\_**.

### Create an Upgrade Codeunit

To create an upgrade codeunit, follow these steps:

1.  Create a new .al file in the src folder.

2.  Name the file **Upgrade.Codeunit.al**.

3.  Add the following code in the Upgrade.Codeunit.al file:

    ```al
    codeunit 50201 "Salespeople Upgrade"
    {
        Subtype = Upgrade;

        var
            UpdateSalespeopleLbl: Label 'PublisherAffix-UpdateSalespeople-ID-20260524', Locked = true;
            UpgradeNotSupportedErr: Label 'You can''t upgrade from version 1.0.0.1.';

        trigger OnCheckPreconditionsPerCompany()
        var
            myAppInfo: ModuleInfo;
        begin
            // DataVersion is the version of the app that you're upgrading from.
            NavApp.GetCurrentModuleInfo(myAppInfo);
            if myAppInfo.DataVersion = Version.Create(1, 0, 0, 1) then
                Error(UpgradeNotSupportedErr);
        end;

        trigger OnUpgradePerCompany()
        begin
            UpdateSalespeople();
        end;

        local procedure UpdateSalespeople()
        var
            UpgradeTag: Codeunit "Upgrade Tag";
        begin
            if UpgradeTag.HasUpgradeTag(UpdateSalespeopleLbl) then
                exit;

            RenameSalespeople();

            UpgradeTag.SetUpgradeTag(UpdateSalespeopleLbl);
        end;

        local procedure RenameSalespeople()
        var
            SalespersonPurchaser: Record "Salesperson/Purchaser";
            Counter: Integer;
            OldSalespersonCode, NewSalespersonCode : Code[20];
        begin
            for Counter := 1 to 5 do begin
                Clear(SalespersonPurchaser);
                OldSalespersonCode := 'SP_' + Format(Counter);
                NewSalespersonCode := 'SP ' + Format(Counter);
                if SalespersonPurchaser.Get(OldSalespersonCode) then
                    SalespersonPurchaser.Rename(NewSalespersonCode);
            end;
        end;

        [EventSubscriber(ObjectType::Codeunit, Codeunit::"Upgrade Tag", 'OnGetPerCompanyUpgradeTags', '', false, false)]
        local procedure OnGetPerCompanyUpgradeTags(var PerCompanyUpgradeTags: List of [Code[250]])
        begin
            PerCompanyUpgradeTags.Add(UpdateSalespeopleLbl);
        end;
    }
    ```

### Test the Upgrade code

To test the code in the upgrade codeunit, follow these steps:

1.  In Visual Studio Code, use the Ctrl+F5 shortcut, or the Command Palette, to publish your app.

2.  Business Central now opens.

3.  Open the **Salespeople/Purchasers** page.

4.  Nothing has changed, because your upgrade code did not execute. In order for upgrade code to run, you need to increment the version number in the app.json file.

5.  Open the app.json file.

6.  In the app.json file set the version to **1.0.0.1**.

7.  In Visual Studio Code, use the Ctrl+F5 shortcut, or the Command Palette, to publish your app.

8.  Business Central now opens.

9.  Open the **Salespeople/Purchasers** page.

10. The codes of the recently published salespeople have now changed. The underscore was replaced by a space.

11. Open the app.json file.

12. In the app.json file set the version to **1.0.0.2**.

13. In Visual Studio Code, use the Ctrl+F5 shortcut, or the Command Palette, to publish your app.

14. An error is thrown: **You can't upgrade from version 1.0.0.1.** This is expected. The **OnCheckPreconditionsPerCompany()** trigger in your upgrade codeunit stops the upgrade when the version of the app you're upgrading from is 1.0.0.1.
