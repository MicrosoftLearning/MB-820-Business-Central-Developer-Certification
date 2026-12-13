# MB-820 lab fixes: change summary

Replacements for the files in `Instructions/Labs/`. The labs no longer carry numbers: each one is named by the learning path and module it supports. Delete the old `LAB_00`–`LAB_06` files when you add these, and update any link that points to an old lab URL.

## Renamed labs

| Old file | New file | New title |
|---|---|---|
| LAB_00_Setup your environment.md | LP2-M1_Environment_setup.md | LP2 M1: Set up your environment and software |
| LAB_06_Setup_source_control_Git_in_an_extension.md | LP2-M1_Git_source_control.md | LP2 M1: Set up source control with Git |
| LAB_01_Create_extension_containing_table.md | LP3-M1_Tables_and_pages_extension.md | LP3 M1: Create an extension with a table, table extension, pages, and page extension |
| LAB_04_Add_a_column_and_layout_to_base_report.md | LP3-M2_Base_report_column_and_layout.md | LP3 M2: Add a column and layout to a base report |
| LAB_02_Implement_installation_and_upgrade_code_extension.md | LP3-M3_Installation_and_upgrade_code.md | LP3 M3: Implement installation and upgrade code in an extension |
| LAB_03_Add_a_Rolecenter_and_Profile.md | LP4-M1_Role_Center_and_profile.md | LP4 M1: Add a Role Center and profile |
| LAB_05_Develop_Custom_API_pages_and _queries.md | LP6-M2_Custom_API_pages_and_queries.md | LP6 M2: Develop custom API pages and queries |

The new file names sort in course order on the lab index page. App and project names inside the steps now use the same label (for example, **LP3 M1 Vendor Rating** instead of **Lab 01 Vendor Rating**).

## Changes in every lab

- **Module label:** updated to the new course's learning path and module.
- **Code blocks:** removed the stray `al-languageCopy` text that sat inside each code block, so students who copy the code no longer paste it into their files. Re-indented the code and tagged each block as AL.
- Fixed "In the the", "VScode" (now Visual Studio Code) and "CTRL+F5" (now Ctrl+F5).

## Lab-specific changes

| Lab | Module | Other changes |
|---|---|---|
| LP2 M1: Set up your environment and software | LP2 M1: Configure and manage a Business Central development environment | Title "Lab 0: Setup" is now "Set up". "Saas" is now "SaaS". Duration set to 15 minutes (estimate, not yet timed in class). |
| LP2 M1: Set up source control with Git | LP2 M1: Configure and manage a Business Central development environment | Header title was "Lab 05: Develop custom API pages and queries" and is now "Set up source control with Git". This fixes the duplicate on the index page. Git commands are now in code blocks. Duration set to 10 minutes (estimate, not yet timed in class). |
| LP3 M1: Create an extension with a table... | LP3 M1: Build and extend Business Central tables and pages | The list page file is now VendorRatingList.Page.al; it reused the card page's file name before. "Vendor.TableExt.al.al" is now "Vendor.TableExt.al". "Vandor" is now "Vendor". Each step now says page, page extension or permission set instead of "Add the code to the table". Added a lead-in for the Vendor List page extension. |
| LP3 M2: Add a column and layout to a base report | LP3 M2: Build and extend reports in Business Central | Layout name `StandardSalesInvoice.rdlc` is now `LP3M2VendorPurchaseList`. The full report extension now shows where the rendering section goes. The layout steps had the wrong lead-in ("To create a report extension"), and step numbering restarted at 1 partway through; both fixed. |
| LP3 M3: Implement installation and upgrade code | LP3 M3: Develop codeunits in Business Central | **Code fix:** `UpdateSalespeople` was declared twice. The rename procedure is now `RenameSalespeople`. **Code fix:** added the `OnCheckPreconditionsPerCompany` trigger that step 14 expects. It stops an upgrade from version 1.0.0.1. Step 14 now shows the error text and says the error is expected. |
| LP4 M1: Add a Role Center and profile | LP4 M1: Customize the Business Central UI and implement onboarding | Fixed "torun", "**AL Go!**command", "The first part is will be" and the missing closing quote. The profile code block is now inside its list step. The heading "Create a profile page" is now "Create a profile". |
| LP6 M2: Develop custom API pages and queries | LP6 M2: Implement Business Central APIs by using AL | The deploy heading was "Deploy your Lab 04 Reporting app" and is now "Deploy your LP6 M2 APIs app". Added verify steps: check Extension Management, then an optional GET request to the items and itemLedgers endpoints. |

## Test before you merge

- **LP3 M3 lab:** run the whole lab in a sandbox. Confirm that publishing 1.0.0.1 renames the salespeople and that publishing 1.0.0.2 shows the new error.
- **LP3 M2 lab:** confirm the renamed layout publishes and appears as a second layout for report 309.
- **LP6 M2 lab:** confirm the endpoint URL format in the optional step works with the API client your trainers use.
- **LP2 M1 labs:** durations are estimates (15 and 10 minutes). Confirm them the first time the labs run in class.
