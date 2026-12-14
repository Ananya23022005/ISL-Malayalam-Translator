# Bridging Silence: Indian Sign Language Translator

## About
A real-time system that recognises Indian Sign Language (ISL) gestures and converts them into Malayalam text and audio. It aims to make communication easier between sign language users and Malayalam speakers.

## How it works
1. The camera captures the hand gesture
2. MediaPipe detects the hand landmarks
3. A trained machine learning model classifies the gesture
4. The result is shown as Malayalam text
5. Text-to-speech reads it aloud in Malayalam

## Tools used
Python, MediaPipe, Django, machine learning, text-to-speech

## Model file
Download `isl_model.pkl` from (https://drive.google.com/file/d/11mNbTBsMNYS_AA0aX5dffw7zBtLKVUEk/view?usp=sharing).

## Dataset
The gesture features used for training are available on (https://drive.google.com/file/d/1yYfWeXqLADMxpNAlaABcGFPwtyXzFK12/view?usp=sharing).

## Results
The gesture classification model achieved about 87% training accuracy.

## My contribution
This was a team project with shared responsibilities. I worked across every part of it, from gesture recognition to Malayalam text and audio output.

## Team
Ananya A K, Ann Maria, Hrithika Shyju, Justin Tomy

## Presentation
Presented at the 17th International Conference on Science and Innovative Engineering (ICSIE 2026), Chennai, April 2026.

## Screenshots
<img width="366" height="481" alt="Gesture Identification" src="https://github.com/user-attachments/assets/a14d14ea-3f76-4836-bee9-4cfc8b0d19b5" />
<img width="890" height="403" alt="Gesture to malayalam Text and Audio Output" src="https://github.com/user-attachments/assets/754e9c81-cd3c-4da3-b97d-774e30b6f357" />
<img width="512" height="363" alt="ISL Gesture" src="https://github.com/user-attachments/assets/dc0ec521-4878-4aad-9d68-aff9d43ad856" />

## Credits
The sign animation module (`sign_animation` folder) is based on [Sign Translate](https://github.com/sign/translate) by Amit Moryossef, licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). It is used here for non-commercial, educational purposes and remains under that licence.

Changes made by our team: connected it to our Django app

## How to run (Windows)
```
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

For the sign animation module, run this once from the project folder:
```
cd sign_animation
npm install
```

An internet connection and a webcam are needed.





