\# AI-Assisted Program Comprehension and System Analysis



\*\*Student:\*\* Ambar2305  

\*\*Project:\*\* UPM Swing Maintenance  

\*\*Repository:\*\* https://github.com/ryuhanbin/swe4351-upm-swing-maintenance  

\*\*Contribution:\*\* Program comprehension and system documentation



\## 1. Introduction



This document presents an analysis of the UPM Swing Maintenance project. The purpose is to understand the application's main functionalities, important classes, component relationships, execution flow, and database format handling.



AI assistance was used to support program comprehension. The explanations were checked against the actual Java source code to identify incomplete explanations and correct them.



\## 2. Project Architecture Overview



The inspected source code can be understood through four main areas:



1\. \*\*Presentation Layer:\*\* Handles the graphical user interface using Java Swing.

2\. \*\*Application Logic:\*\* Coordinates user actions and database operations.

3\. \*\*Database Layer:\*\* Represents and manages password database information.

4\. \*\*Persistence and Security Layer:\*\* Handles database file storage and encryption.



\### Main Components



| Component | Main responsibility |

|---|---|

| `MainWindow.java` | Main application window and GUI event handling. |

| `DatabaseActions.java` | Coordinates database-related actions initiated through the GUI. |

| `PasswordDatabase.java` | Represents the password database and manages account information. |

| `PasswordDatabasePersistence.java` | Handles loading and saving database files. |

| `EncryptionService.java` | Provides encryption and related cryptographic operations. |



\## 3. Important Classes and Responsibilities



\### 3.1 MainWindow



\*\*Location:\*\* `src/com/\_17od/upm/gui/MainWindow.java`



`MainWindow` extends Java Swing's `JFrame` and implements `ActionListener`.



Its responsibilities include:

\- Providing the main graphical application window.

\- Initializing the user interface.

\- Handling GUI actions.

\- Creating a `DatabaseActions` instance to coordinate database operations.



\### 3.2 DatabaseActions



\*\*Location:\*\* `src/com/\_17od/upm/gui/DatabaseActions.java`



`DatabaseActions` coordinates database operations triggered by the graphical interface.



One example is the `newDatabase()` workflow, which:

\- Requests a file location from the user.

\- Obtains and confirms the master password.

\- Creates a `PasswordDatabase` instance.

\- Creates a `PasswordDatabasePersistence` instance using the master password.

\- Saves the database and continues the database-opening workflow.



\### 3.3 PasswordDatabase



\*\*Location:\*\* `src/com/\_17od/upm/database/PasswordDatabase.java`



`PasswordDatabase` represents the application's password database.



Its responsibilities include:

\- Maintaining database information.

\- Managing account records.

\- Providing operations to add, delete, and retrieve accounts.

\- Maintaining database-related information such as revision and options.



\### 3.4 PasswordDatabasePersistence



\*\*Location:\*\* `src/com/\_17od/upm/database/PasswordDatabasePersistence.java`



This class manages database file persistence.



Its responsibilities include:

\- Saving database information.

\- Loading database information.

\- Supporting multiple database format versions.

\- Working with encryption services to protect database information.



The class contains two overloaded `load()` methods with different responsibilities. Their differences are explained in Section 7.



\### 3.5 EncryptionService



\*\*Location:\*\* `src/com/\_17od/upm/crypto/EncryptionService.java`



`EncryptionService` provides cryptographic functionality used by the persistence component.



The inspected implementation includes:

\- AES encryption in CBC mode.

\- PKCS7 padding.

\- SHA-256 digest functionality.

\- Key derivation using `PKCS12ParametersGenerator`.

\- Random salt generation.



\## 4. Execution Flow: Creating a New Database



The following execution path was identified from the source code:



1\. The user interacts with the graphical interface in `MainWindow`.

2\. The GUI action is coordinated through `DatabaseActions`.

3\. The `newDatabase()` method begins the database creation workflow.

4\. The application requests a file location and master password from the user.

5\. A `PasswordDatabase` object is created.

6\. A `PasswordDatabasePersistence` object is initialized using the master password.

7\. The persistence component saves the database.

8\. The workflow continues with the database-opening process.



This execution path demonstrates how the graphical interface, application logic, database representation, and persistence components work together.



\## 5. Component Relationships



The inspected source code indicates the following relationships:



\- `MainWindow` creates and uses `DatabaseActions`.

\- `DatabaseActions` coordinates operations involving `PasswordDatabase` and `PasswordDatabasePersistence`.

\- `PasswordDatabasePersistence` works with `PasswordDatabase` to store and retrieve database information.

\- `PasswordDatabasePersistence` uses encryption functionality to protect database information.



These relationships show how the application separates user interaction, database management, file persistence, and security responsibilities.



\## 6. AI-Assisted Program Comprehension



AI assistance was used to understand the responsibilities of the Java classes, explain database loading methods, and identify important execution paths.



The AI-generated explanations were checked against the actual source code. In particular, both overloaded `load()` methods in `PasswordDatabasePersistence.java` were inspected to verify database version handling and exception behaviour.



\## 7. Verification of the Two Database Loading Methods



\*\*Source file:\*\* `src/com/\_17od/upm/database/PasswordDatabasePersistence.java`



The class contains two overloaded methods:



1\. `load(File databaseFile)`

2\. `load(File databaseFile, char\[] password)`



\### 7.1 First Method: load(File databaseFile)



This method loads a database using an already configured `encryptionService`.



Its main operations are:



1\. Reads the database file using `readFile(databaseFile)`.

2\. Checks the minimum file length.

3\. Checks for the `UPM` header.

4\. Reads the database version.

5\. Supports versions 2 and 3.

6\. Extracts the salt and encrypted database bytes.

7\. Decrypts the data using `encryptionService.decrypt()`.

8\. Reads the revision, database options, and account information.

9\. Creates a `PasswordDatabase` object.



For version 2, the method uses the system default character set. For version 3, it uses UTF-8.



If decryption throws a `CryptoException`, the method converts it into an `InvalidPasswordException`.



If the modern `UPM` header is absent, it also throws `InvalidPasswordException`. The source-code comment explains that the calling method can request a password and call the second overload to handle older formats.



\### 7.2 Second Method: load(File databaseFile, char\[] password)



This method accepts both a database file and a master password.



It supports modern database versions 2 and 3, as well as older versions 1.0.0 and 1.1.0.



For versions 2 and 3:

\- It extracts the salt and encrypted data.

\- Creates an `EncryptionService` using the supplied password and salt.

\- Decrypts the database.

\- Reads the revision, database options, and account information.



For older formats:

\- It treats the file as a legacy database format.

\- Extracts the salt and encrypted data.

\- Uses `DESDecryptionService.decrypt()` to decrypt the data.

\- Reads the database header using `DatabaseHeader`.



The method then checks the older database version.



\*\*Version 1.0.0:\*\*

\- Creates a default `Revision`.

\- Creates default `DatabaseOptions`.



\*\*Version 1.1.0:\*\*

\- Reads the revision from the database.

\- Reads the database options from the database.



After loading an older format, it initializes an `EncryptionService` using the supplied password so it is ready for a later save operation.



\### 7.3 Comparison of Both Methods



| Feature | `load(File)` | `load(File, char\[])` |

|---|---|---|

| Accepts master password as parameter | No | Yes |

| Version 1.0.0 | Not supported | Supported |

| Version 1.1.0 | Not supported | Supported |

| Version 2 | Supported | Supported |

| Version 3 | Supported | Supported |

| Modern encryption | Uses existing `EncryptionService` | Creates `EncryptionService` from password and salt |

| Legacy DES decryption | Not supported | Supported |



The main difference is that the second method provides a password-based loading path and supports legacy database formats.



\### 7.4 How InvalidPasswordException Is Used



The source code shows that `InvalidPasswordException` is used in more than one situation.



\*\*First situation: Modern database decryption\*\*



Both methods catch `CryptoException` during modern database decryption and throw `InvalidPasswordException`.



\*\*Second situation: Legacy database detection\*\*



The first method throws `InvalidPasswordException` when the modern `UPM` header is absent. Its comment explains that the caller can then request the password and invoke the second method.



\*\*Third situation: Legacy database decryption\*\*



The second method catches `CryptoException` from `DESDecryptionService.decrypt()` and throws `InvalidPasswordException`.



Therefore, `InvalidPasswordException` does not exclusively indicate an incorrect password. In the first method, it is also used to signal that the database may require the legacy-loading path.



\## 8. AI Explanation Verification Record



\### Initial AI-generated explanation



The initial documentation described `PasswordDatabasePersistence` as a class that supports multiple database format versions.



\### Identified incomplete explanation



The explanation was too general because it did not identify:

\- The different responsibilities of the two overloaded `load()` methods.

\- The exact supported database versions for each method.

\- The use of DES decryption for older database formats.

\- The use of `InvalidPasswordException` to trigger the legacy-loading workflow.



\### Source-code verification



The following implementation details were checked directly in `PasswordDatabasePersistence.java`:



\- `if (dbVersion == 2 || dbVersion == 3)` confirms modern version handling.

\- `DESDecryptionService.decrypt(password, salt, encryptedBytes)` confirms legacy decryption.

\- The version checks for `"1.1.0"` and `"1.0.0"` confirm the older formats supported.

\- The `InvalidPasswordException` statements confirm the exception behaviour described in Section 7.4.



\### Corrected explanation



`PasswordDatabasePersistence` supports different database formats through two overloaded loading methods. The first method handles modern database versions 2 and 3 using an existing encryption service. The second method also supports legacy versions 1.0.0 and 1.1.0 using DES decryption. The first method uses `InvalidPasswordException` when the modern header is absent so that the calling code can request a password and attempt legacy loading.



This verification demonstrates why AI-generated explanations must be checked against the actual source code.



\## 9. Conclusion



This analysis identifies the responsibilities and relationships of important components in the UPM Swing Maintenance project.



The application uses Java Swing for its graphical interface, separates database operations from database representation, and provides dedicated components for persistence and encryption.



The comparison of the two database loading methods also demonstrates how the application maintains backward compatibility with older database formats.



AI assistance helped with program comprehension, while direct source-code inspection was necessary to verify and improve the explanation.

