This is written by phone so don't take this as 100% accurate until this sentence is removed. This is a temporary very quick documentation of the json file that is used for import and export. Always start by doing an export from Mensinator app and NEVER change the values for the settings! If these fields are changed we cannot guarantee functionality of the app!

We do not currently support import of data from other apps. Use thid at your own risk and ONLY edit the period dates and ovulation dates! Always do an export first so that you can then fill in period dates and ovulation dates, that will give you the most chance to succeed! 

`{`
  `"periods": [`
    `{`
      `"id": <integer>, `
      `"date": <string>, `
      `"period_id": <integer> //this is used for grouping dates together to one cycle `
    `},`
    `// ... more period objects`
  `],`
  `"symptoms": [`
    `{`
      `"id": <integer>, `
      `"symptom_name": <string>, `
      `"active": <integer>`
    `},`
    `// ... more symptom objects`
  `],`
  `"symptom_date": [`
    `{`
      `"id": <integer>, `
      `"symtom_date": <string>, `
      `"symptom_id": <integer> `
    `},`
    `// ... more symptom_date objects`
  `],`
  `"ovulations": [`
    `{`
      `"id": <integer>, `
      `"date": <string> `
    `},`
    `// ... more ovulation objects`
  `],`
  `"app_settings": [`
    `{`
`// a lot of stuff goes on here, I'm to tired to document `
      `"setting_key": <string>, `
      `"setting_value": <string> `
    `},`
    `// ... more app_settings objects`
  `]`
`}`