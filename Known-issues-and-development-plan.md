+ On Safari Private mode, unable to login
  + Caused by safari disabling localstorage in private mode. This bug can be fixed by disabling PIN in safari private mode and always check if localstorage is writable before writing into it. An easier fix would be telling users not to use private mode if JS codes can't write localstorage
+ Do not display unused fields in main table
  + We used to have this feature, but the old implementation is not compatible with current version