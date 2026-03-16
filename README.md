Project 6 - TranslationMe

Submitted by: Eduardo M. Sanchez-Pereyra

TranslationMe is a SwiftUI translation app that allows users to enter text, translate it between languages using the MyMemory Translation API, and store the translation history using Firebase Firestore. Users can view their previous translations and clear the history when desired.

Time spent: 6 hours spent in total

Required Features

The following required functionality is completed:

 Users open the app to a TranslationMe home page with a place to enter a word, phrase or sentence, a button to translate, and another field that should initially be empty

 When users tap translate, the word written in the upper field translates in the lower field. The requirement is only that you can translate from one language to another.

 A history of translations can be stored (in a scroll view in the same screen)

 The history of translations can be erased

Optional Features

The following optional features are implemented:

 Add a variety of choices for the languages

 Add UI flair

Additional Features

The following additional features are implemented:

 Firebase Firestore integration to persist translation history

 Language selection using dropdown pickers

 Automatic decoding of URL-encoded API responses

 Clean SwiftUI layout with cards for translation history

Video Walkthrough

Here's a walkthrough of implemented user stories:

https://www.loom.com/share/cde72e2d4c4c48dbae622453d2f1bfa0

One of the main challenges encountered during this project was setting up Firebase correctly with the iOS app. This included downloading and correctly naming the GoogleService-Info.plist file and linking Firebase packages using Swift Package Manager. Another challenge was configuring Firestore permissions so the app could read and write translation history during development.

Additionally, the MyMemory API sometimes returns URL-encoded text (such as %20 instead of spaces), which required decoding the response before displaying it in the UI.

License
Copyright 2026 Eduardo M. Sanchez-Pereyra

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
