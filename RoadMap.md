1. setup rollup config
   * rollup.config.js must be generic
   * build.mjs and dev.mjs to call rollup child process passing in args
   * able to call node ./build.mjs {PACKAGE_NAME(s)} and will start the build script for each of those packages
  able to call node ./dev.mjs {PACKAGE_NAME} and will start dev script (rollup -wc)
   * able to call node ./build.mjs {PACKAGE_NAME(s)} --formats {format type eg cjs} and will compile to targets
