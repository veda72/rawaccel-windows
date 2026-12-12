To sign for ARCH
  - from <project root>\ARCH\Release\ to .\ARCH\, copy
    - installer.exe
    - uninstaller.exe
    - driver\
  - change CERT_NAME definition at the top of .\ARCH\sign.ps1
  - run .\ARCH\sign.ps1
  - submit .\ARCH\disk1\rawaccel-windows.cab to MS Partner Center: https://partner.microsoft.com/en-us/dashboard/hardware/driver/New
  - extract rawaccel-windows.sys from submission to .\ARCH\driver\ 