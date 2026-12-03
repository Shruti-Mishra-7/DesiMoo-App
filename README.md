# DesiMoo

DesiMoo is a Flutter prototype exploring how on-device image classification can help users learn about Indian cattle breeds. It combines a mobile interface with a TensorFlow Lite model and breed reference information. The project is a learning and demonstration app, not a validated agricultural or veterinary tool.

## What the app includes

- Capture a cattle photo with the camera or choose one from the gallery, then crop it before classification.
- Run the bundled TensorFlow Lite model on the image and display a breed result with available reference details.
- Browse a breed library and view cattle saved during the app session.
- Select English, Hindi, or Marathi for the interface and voice guidance.
- Explore account and marketplace screens backed by MongoDB-related code.

Some account, saved-record, and marketplace behavior depends on a working database configuration. Availability and completeness may vary; treat this as a prototype.

## Built with

- **Flutter and Dart** for the app (`pubspec.yaml` supports Dart `>=3.2.0 <4.0.0`).
- **TensorFlow Lite** (`tflite_flutter`) for local model inference.
- **image_picker** and **image_cropper** for selecting and cropping photos.
- **flutter_tts** for spoken guidance and breed information.
- **MongoDB Dart driver** for database-backed functionality.

## Run locally

Install the Flutter SDK and the platform toolchain for the device you plan to use. Then:

```bash
git clone https://github.com/Shruti-Mishra-7/DesiMoo-App.git
cd DesiMoo-App
flutter pub get
flutter run
```

The app initializes its MongoDB connection during startup. Review the database configuration in `lib/mongo_database.dart` before running it; use your own appropriately secured backend configuration. Do not publish database credentials in a mobile application or commit secrets to the repository. Any credentials previously exposed in source control should be rotated.

## Model and data

The app loads its model from `assets/model/best_float16.tflite` and reads class names from `assets/model/labels.txt`. Breed reference images are in `assets/breeds/`.

This repository does not document the training dataset, its size, model evaluation results, or a reproducible training pipeline. Verify that the model output classes and label file match before relying on predictions; results should be treated as experimental and may be incorrect.

## Project contributions

My contributions included ideation, Flutter frontend development, collecting and annotating data, model training, and integrating the model into the app.

## Development checks

```bash
flutter analyze
flutter test
```

The current widget test is still Flutter's starter counter test; it does not yet verify DesiMoo behavior.

## Repository

[github.com/Shruti-Mishra-7/DesiMoo-App](https://github.com/Shruti-Mishra-7/DesiMoo-App)
