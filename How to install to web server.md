# How to install to web server

Planning Poker application can be very easily installed on Internet Information Server 7.0 or higher. Following software must be installed before installing Planning Poker.
* Internet Information Server 7.0 or higher with ASP.NET component. It is component of MS Windows and must be installed using "Turn Windows features on or off".
* .NET Framework runtime 4.0 or higher http://www.microsoft.com/en-us/download/details.aspx?id=17851

Then installation of Planning Poker is done in following steps.

1. Download file **PlanningPoker_Web.zip** from latest release.
2. Unzip content of the file to folder of IIS. For example "C:\inetpub\wwwroot\PlanningPoker".
3. Open IIS Management Console (Administrative Tools / IIS Console).
4. Browse to PlanningPoker folder you unzipped files to.
5. Right-click the folder and select **Convert to Application**.
6. In **Application pool** select **ASP.NET v.4.0**. If you cannot see this option, then ASP.NET 4.0 is not properly installed.

![Create application](images/CreateApplication.png)