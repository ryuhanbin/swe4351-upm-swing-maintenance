# Program Comprehension: Add Account Execution Flow
**Contributor:** Faiz  
**Task:** SWE4351 Assignment 1 – Task 3 (Program Comprehension & Verification)

## End-to-End Execution Flow
1. **UI Trigger (`MainWindow.java`)**
   * User clicks **Account -> Add** in the menu bar or the **Add Account** toolbar icon.
   * The action listener invokes `databaseActions.addAccount()`.

2. **Action Handler & Input Dialog (`DatabaseActions.java` & `AccountDialog.java`)**
   * `DatabaseActions.addAccount()` opens `AccountDialog` in creation mode (`editing = false`).
   * User inputs *Account Name*, *User ID*, *Password* (or uses the built-in random password generator), *URL*, and *Notes*, then clicks **OK**.
   * `AccountDialog` validates that the account name is non-empty and not a duplicate, then constructs an `AccountInformation` object.

3. **Model Update & Encrypted Persistence (`PasswordDatabase.java` & `PasswordDatabasePersistence.java`)**
   * `DatabaseActions` adds the new `AccountInformation` instance to the in-memory `PasswordDatabase` via `database.addAccount(ai)`.
   * `PasswordDatabasePersistence.save(database)` is called to serialize and encrypt the database using `EncryptionService` (256-bit AES) and write the `.upm` file to disk.

4. **UI List Refresh (`SortedListModel.java`)**
   * `MainWindow` refreshes the displayed account list via `SortedListModel` so the new account appears immediately in alphabetical order.