Microsoft documentation on file upload best practices - https://docs.microsoft.com/en-us/aspnet/core/mvc/models/file-uploads?view=aspnetcore-3.0

### Security considerations
Use caution when providing users with the ability to upload files to a server. Attackers may attempt to:

* Execute denial of service attacks.
* Upload viruses or malware.
* Compromise networks and servers in other ways.

### Security steps that reduce the likelihood of a successful attack are:
* Upload files to a dedicated file upload area on the system, preferably to a non-system drive. Using a dedicated location makes it easier to impose security restrictions on uploaded files. Disable execute permissions on the file upload location.
* Never persist uploaded files in the same directory tree as the app.†
* Use a safe file name determined by the app. Don't use a file name provided by the user or the untrusted file name of the uploaded file.† To display an untrusted file name in a UI or in a logging message, HTML-encode the value.
* Only allow a specific set of approved file extensions.
* Check the file format signature to prevent a user from uploading a masqueraded file.† For example, don't permit a user to upload an .exe file with a .txt extension.
* Verify that client-side checks are also performed on the server.† Client-side checks are easy to circumvent.
* Check the size of an uploaded file and prevent uploads that are larger than expected.†
* When files shouldn't be overwritten by an uploaded file with the same name, check the file name against the database or physical storage before uploading the file.
* Run a virus/malware scanner on uploaded content before the file is stored.