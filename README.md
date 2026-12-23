# barKoder Cordova Barcode Scanner Plugin

Integrate native barcode scanning into **Apache Cordova applications for Android and iOS** with the official barKoder Cordova plugin. The plugin connects Cordova's JavaScript layer to the native barKoder Barcode Scanner SDK, providing reliable barcode capture for logistics, retail, manufacturing, automotive, field-service and identity workflows.

Use it when your Cordova application needs an embedded camera scanner with support for common barcode formats plus advanced scanning modes for difficult real-world codes.

## Quick links

- **Cordova Barcode Scanner SDK:** [https://barkoder.com/barcode-scanner-sdk/frameworks/cordova](https://barkoder.com/barcode-scanner-sdk/frameworks/cordova)
- **npm package:** [https://www.npmjs.com/package/barkoder-cordova](https://www.npmjs.com/package/barkoder-cordova)
- **Installation guide:** [https://barkoder.com/docs/v1/cordova/cordova-installation](https://barkoder.com/docs/v1/cordova/cordova-installation)
- **Examples:** [https://barkoder.com/docs/v1/cordova/cordova-examples](https://barkoder.com/docs/v1/cordova/cordova-examples)
- **API reference:** [https://barkoder.com/docs/v1/cordova/cordova-sdk-api-reference](https://barkoder.com/docs/v1/cordova/cordova-sdk-api-reference)
- **Full demo app:** [https://github.com/barKoderSDK/barkoder-cordova-full-demo-app](https://github.com/barKoderSDK/barkoder-cordova-full-demo-app)
- **Free trial:** [https://barkoder.com/trial](https://barkoder.com/trial)

## Key capabilities

barKoder is designed for production barcode capture workflows where speed and decode reliability matter. Depending on the license and configuration, the SDK supports capabilities such as:

- 30+ 1D and 2D barcode symbologies, including QR Code, Data Matrix, PDF417, Code 128, Code 39, EAN/UPC, Aztec, DotCode and GS1 formats
- [Direct Part Marking (DPM) scanning](https://barkoder.com/barcode-scanner-sdk/dpm) for difficult Data Matrix codes on metal, plastic and other industrial surfaces
- [Batch MultiScan](https://barkoder.com/barcode-scanner-sdk/batch-multiscan) for decoding multiple barcodes in a single camera view
- [VIN barcode scanning](https://barkoder.com/barcode-scanner-sdk/vin-scanning) for automotive workflows
- [MRZ scanning](https://barkoder.com/barcode-scanner-sdk/mrz) for passports, ID cards and travel documents
- Continuous scanning, image/gallery scanning and configurable regions of interest
- Advanced decoding for damaged, deformed, low-quality and blurry barcodes
- On-device scanning for normal mobile scanning workflows

For the complete feature set and platform-specific configuration options, use the official documentation linked below.


## Installation

Install the plugin from the Cordova CLI:

```bash
cordova plugin add barkoder-cordova
```

Then complete the native camera permissions and project configuration described in the [Cordova installation guide](https://barkoder.com/docs/v1/cordova/cordova-installation).

## Examples

Use the official documentation for current initialization and API examples:

- [Cordova examples](https://barkoder.com/docs/v1/cordova/cordova-examples)
- [Cordova API reference](https://barkoder.com/docs/v1/cordova/cordova-sdk-api-reference)
- [Full Cordova demo app](https://github.com/barKoderSDK/barkoder-cordova-full-demo-app)

## Trial license

You can evaluate barKoder in your own application with a free trial license:

**[Get a free barKoder SDK trial](https://barkoder.com/trial)**

The SDK can be initialized without a valid license for integration testing, but decoded results may be partially masked or marked as unlicensed. Use a valid trial or production license for complete results and licensed functionality.

Do not publish a trial license in a production application or public source repository.


## Support

Need help with integration or testing?

- Documentation: [https://barkoder.com/docs/v1/home](https://barkoder.com/docs/v1/home)
- Technical support: [support@barkoder.com](mailto:support@barkoder.com)
- Sales and licensing: [sales@barkoder.com](mailto:sales@barkoder.com)

## License key

The app reads the key from `VITE_BARKODER_LICENSE_KEY`: copy `.env.example` to `.env` and put your key there (a [free trial key](https://barkoder.com/trial) runs 30 days on up to 25 devices). `.env` is not committed, and the value is built into the app, so rebuild after changing it.

## License

This app's code is under the MIT license (see the `LICENSE` file). Use of the barKoder SDK itself is subject to the applicable barKoder license agreement.
