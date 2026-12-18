# QuNectBackup

VB.Net project using System.Data.Odbc to copy entire tables from QuickBase to CSV files

Downloads entire tables from QuickBase (http://www.quickbase.com) to CSV files. Optionally will download file attachments and their revisions as well.

QuNect Backup allows you to back up any size QuickBase table to a CSV (comma separated values) file on your local hard drive. QuNect Backup will download file attachments including all revisions, not just the current revision. The corresponding value in the file attachment field is then set to a file URL that points to the local copy of the current revision of that file. QuNect Backup can also be scheduled to run using Windows Scheduler for unattended operation. QuNect Backup is available for a 30 day free trial. After the trial expires a license for QuNect ODBC for QuickBase is required. Licensees of QuNect ODBC for QuickBase can use QuNect Backup for free. QuNect Backup requires MS Windows and .NET Framework 4.5.

The process exits with code 1 if a table backup fails or is cancelled, including when a requested attachment cannot be downloaded. Failures are retained for the lifetime of the process even if later backups succeed. Automated runs also exit with code 1 if table discovery fails. When a table or filtered result has no records, its backup still includes a .fids file and a CSV containing the column header row.

On the Options tab, select Log activity including errors and browse for a log file to enable command-line logging. Set the modified-record hours, field selection, and Unicode driver before using Show command line. The generated arguments include the log path as argument 10 (an empty string disables the log), the hours and field options as argument 11, and the Unicode setting as argument 12. The default field selection excludes Report Link and Formula URL fields.
