## Top level

```
.
├── app               - Electron main process 
├── dist              - app distribution packages
├── docs              - puppetry.app site
├── examples          - Gmail bridge example
├── jest-pkg          - Jest project artifacts
├── node_modules      - NPM modules
├── project-demo      - Demo project
├── project-test      - Project to test all methods
├── screenshots       - Screenshots made with Ctrl-Shift-Alt-4
└── src               - Electron main process 
```


## Electron Main Process 
```
app
├── assets               - app CSS and images
├── build                - build artifacts
├── constant             - constants shared between rocesses
├── main
│   └── vendor
│       └── puppeteer    - Puppeteer device descriptors
├── recorder
│   ├── puppeteer        - Puppeteer device descriptors (in recorder view)  
│   ├── service          - Building targets utils
│   └── webview          - Recorder JavaScript to run on the target
├── resources
│   └── macos            - Mac DMG artifacts
├── __tests__
├── types                - JSDoc types
└── vendor
    └── smalltalk        - Smalltalk (http://github.com/coderaiser/smalltalk) custom build
```