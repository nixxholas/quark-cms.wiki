Welcome to the quark-cms wiki!

## Setting up Quark

Create your appsettings.json in the root of the Delta.WebApp project.
`{`
  `"Logging": {`
    `"LogLevel": {`
      `"Default": "Warning"`
    `}`
  `},`
  `"AllowedHosts": "*",`
  `"ConnectionStrings": {`
    `"Trinity:Auth": "",`
    `"Trinity:Characters": "",`
    `"Trinity:Hotfixes": "",`
    `"Trinity:World": ""`
  `}`
`}`

## Developer Useful Tips
### Scaffolding from a Core
`dotnet ef dbcontext scaffold "Server=<ip>;User ID=<username>;Password=<password>;Database=<schema>;" MySql.Data.EntityFrameworkCore -c <nameyouwanttogiveDataContext> -p ../Delta.DataAccess -v`