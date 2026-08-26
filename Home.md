# Overview

This repository is a Windows-based document scanning application focused on turning paper submissions into accessible digital records. At a high level, it supports registry/form processing by capturing scanned images, linking them to existing document records within Document Record Service, verifying information, and uploading the images and updating the Document Record in DRS through the API.


# Contents

The codebase is made up of:
- `RegScan` 
  - .NET Framework v4.8
  - WinForm desktop application
  - Primary solution, UI, logic, and API connections to accomplish most features within the app
- `BarCodeScanner`
  - .NET Framework v4.8
  - Custom built class library to facilitate reading and parsing images for barcodes
- `AppConfiguration`
  - NET Framework v4.8
  - Custom built class library to securely read in environment variables

# Next Steps

- To set up this repository locally see the Wiki page for local development
