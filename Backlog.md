# Backlog
- missing commands
  - inject cookies (https://pptr.dev/#?product=Puppeteer&version=v1.10.0&show=api-pagesetcookiecookies)
  - inject JavaScript
  - waitForResponse
- provides command modals with tip blocks for non-developers
  - with e.g. list of most popular for testing HTMLElements 
  - may include tools like select element, select property/attribute from the dependent list
  - may include tools like color Hex to RGB convertor 
- write E2E tests for Puppetry with http://electronjs.org/spectron and https://github.com/avajs/ava
- Drag'n'drop copy with Ctrl for command/test/group
- Drag'n'drop copy show "dead-zones" (e.g. when dragging command over test/group)
- ? optional comment for commands (user describes what they gonna achieve)
   - can be requested as second line in table row under edit mode
- finalize Katalon Recorder parser
  - add missing methods
  - modal window "Import Katalon Recorder XML"
- find out a way to terminate NPM process by click on Cancel button
- ? implement test session recording into a video. the idea is to inject JavaScript with Puppeteer enabling WebRTC recorder pretty much the same way as it is used in Screen Capturer from "Cross-platform Desktop Application Development: Electron, Node, NW.js, and React" book (e.g. with page
.exposeFunction, page.evaluate)
