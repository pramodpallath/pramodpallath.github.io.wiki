TO_CHAR(TRUNC(SYSDATE),'DD-MON-YYYY')

to remove rolemanager module
`<system.web>`
 `<httpModules>`
      `<remove name="RoleManager"/>`
    `</httpModules>`
  `</system.web>`

`<system.webServer>`
    `<modules runAllManagedModulesForAllRequests="true">`
      `<remove name="RoleManager"/>`
    `</modules>`
`</system.webServer>`