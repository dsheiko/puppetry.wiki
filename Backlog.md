# Backlog

## Fixes
- :rotating_light: adjust UI according to the proposal by @teixeira19 (see here https://github.com/dsheiko/puppetry/issues/9)
- :rotating_light: "New project" automatically creates a new suite
- :rotating_light: add to Test Project/Export Project modals optional field BASEURL, possibility to use that a variable in page.goto("{{baseurl}}/path") 
- :two: "Last visited projects" as a manageable list goes both in Open Project modal and Info
- :two: Info screen gets Welcome header (do not look like error)
- :three: Add suite/add test - a faster way to activate (probably keyboard shortcut) 
- :three: Expand row - a faster way to activate (probably Row prop `expandRowByClick` with taking care of Edit/Delete/Save - actually e.stopPropagation works, but not with Confirm delete)

## Features
- :two: refactor FormBuilder for the Snippet System
  - consider in form param validation (e.g. `./src/component/Schema/Params/Page/screenshot.js` when not all of clip params provided). Meaning, on form submit it validates required params, not with test runner. See also https://github.com/dsheiko/puppetry/issues/8
- :two: reconsider setup/teardown login as of https://github.com/dsheiko/puppetry/issues/10
- :four: command sequences by references? https://github.com/dsheiko/puppetry/issues/11
- :two: introduce **snippet system**
  - snippet is a JSONSchema like definition for form builder that allows user to create custom commands
  - can be placed in tools/snippets
  - Puppetry will store enable/disable/remove snippet list in JSON file in app directory
- :four::question: introduce **plugin system** like [VS Code](https://code.visualstudio.com/docs/extensions/example-hello-world) 
- :four::question: storing project/suites **on cloud** according to connected services
- :one: fix snapcraft (`./snap`) configuration to allow cross-platform building automatically
- :two: missing commands
  - inject cookies (https://pptr.dev/#?product=Puppeteer&version=v1.10.0&show=api-pagesetcookiecookies)
  - waitForResponse
- :three::question: provides command modals with tip blocks for non-developers
  - with e.g. list of most popular for testing HTMLElements 
  - may include tools like select element, select property/attribute from the dependent list
  - may include tools like color Hex to RGB convertor 
- :two: improve E2E tests coverage for Puppetry 
- :one: Copy/paste or/and Drag'n'drop copy with Ctrl for command/test/group (https://github.com/dsheiko/puppetry/issues/12)
- :two: Drag'n'drop copy show "dead-zones" (e.g. when dragging command over test/group)
- :one: optional comment for commands (user describes what they gonna achieve)
   - can be requested as second line in table row under edit mode
- :four::question: finalize Katalon Recorder parser
  - add missing methods
  - modal window "Import Katalon Recorder XML"
- :two: find out a way to terminate NPM process by click on Cancel button

## Ideas
- recorder can theoretically included into Puppetry
  - add to `New Suite` dialog a button Record (Generate suite by recording)
  - by clicking the button Puppetry opens a new window with the provided start URL
  - window reminds browser, location input, select like DevTools emulate 
  - Puppetry injects in WebView capturing JavaScript 
     - delegate trick to catch all the click event within body
     - `addEventListener("input", ..)` on all available inputs (observe DOM updates, resubscribe) 
     - `addEventListener("focus/blur", ..)` on all available inputs (observe DOM updates, resubscribe) 
     - setInterval/debounce to capture cursor position
     - setInterval/debounce to capture scrollLeft, scrollTop (all scrollable elements)
     - `addEventListener("size", ..)` 
- study https://github.com/checkly/puppeteer-recorder for how heard it's to create a similar recorder saving in Puppetry format 
- we can also create animated GIF reports (see https://github.com/anishkny/webgif), or rather video by using https://electronjs.org/docs/api/desktop-capturer