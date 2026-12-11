# MB-820 lab fixes: change summary

Drop-in replacements for the files in `Instructions/Labs/`. File names are unchanged, so lab URLs and the links in the course slides keep working.

## Changes in every lab

- **Module label:** updated to the new course's learning path and module.
- **Code blocks:** removed the stray `al-languageCopy` text that sat inside each code block, so students who copy the code no longer paste it into their files. Re-indented the code and tagged each block as AL.
- Fixed "In the the", "VScode" (now Visual Studio Code) and "CTRL+F5" (now Ctrl+F5).

## Lab-specific changes

| Lab | Module (new) | Other changes |
|---|---|---|
| Lab 00 | LP2 M1: Configure and manage a Business Central development environment | Title "Lab 0: Setup" is now "Lab 00: Set up". "Saas" is now "SaaS". Duration placeholder added as a comment. |
| Lab 06 | LP2 M1: Configure and manage a Business Central development environment | Header title was "Lab 05: Develop custom API pages and queries" and is now "Lab 06: Set up source control with Git". This fixes the duplicate on the index page. Git commands are now in code blocks. Duration placeholder added as a comment. |
| Lab 01 | LP3 M1: Build and extend Business Central tables and pages | The list page file is now VendorRatingList.Page.al; it reused the card page's file name before. "Vendor.TableExt.al.al" is now "Vendor.TableExt.al". "Vandor" is now "Vendor". Each step now says page, page extension or permission set instead of "Add the code to the table". Added a lead-in for the Vendor List page extension. |
| Lab 04 | LP3 M2: Build and extend reports in Business Central | Layout name `StandardSalesInvoice.rdlc` is now `Lab04VendorPurchaseList`. The full report extension now shows where the rendering section goes. The layout steps had the wrong lead-in ("To create a report extension"), and step numbering restarted at 1 partway through; both fixed. |
| Lab 02 | LP3 M3: Develop codeunits in Business Central | **Code fix:** `UpdateSalespeople` was declared twice. The rename procedure is now `RenameSalespeople`. **Code fix:** added the `OnCheckPreconditionsPerCompany` trigger that step 14 expects. It stops an upgrade from version 1.0.0.1. Step 14 now shows the error text and says the error is expected. |
| Lab 03 | LP4 M1: Customize the Business Central UI and implement onboarding | Fixed "torun", "**AL Go!**command", "The first part is will be" and the missing closing quote. The profile code block is now inside its list step. The heading "Create a profile page" is now "Create a profile". |
| Lab 05 | LP6 M2: Implement Business Central APIs by using AL | The deploy heading was "Deploy your Lab 04 Reporting app" and is now "Deploy your Lab 05 APIs app". Added verify steps: check Extension Management, then an optional GET request to the items and itemLedgers endpoints. |

## Test before you merge

- **Lab 02:** run the whole lab in a sandbox. Confirm that publishing 1.0.0.1 renames the salespeople and that publishing 1.0.0.2 shows the new error.
- **Lab 04:** confirm the renamed layout publishes and appears as a second layout for report 309.
- **Lab 05:** confirm the endpoint URL format in the optional step works with the API client your trainers use.
- **Labs 00 and 06:** time each lab and replace the duration comment with a real `duration:` line.
