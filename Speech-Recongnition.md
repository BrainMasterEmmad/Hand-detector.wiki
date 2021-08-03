Pip install pipwin
Pip install pyaudio
pip install pyttsx3
pip install SpeechRecongnition
pip install wikipedia
import pyttsx3
engine = pyttsx3.init('sapi5')

voices= engine.getProperty('voices') #getting details of current voice

engine.setProperty('voice', voices[1].id)


def speak(audio):
    engine.say(audio)
    engine.runAndWait()
if __name__=="__main__" :
    speak("Hi what is your name")
import pyttsx3 #pip install pyttsx3
import speech_recognition as sr #pip install speechRecognition
import datetime
import wikipedia #pip install wikipedia
import webbrowser
import os
import smtplib
import speech_recognition as sr

engine = pyttsx3.init('sapi5')
voices = engine.getProperty('voices')
# print(voices[1].id)
engine.setProperty('voice', voices[0].id)


def speak(audio):
    engine.say(audio)
    engine.runAndWait()


def wishMe():
    hour = int(datetime.datetime.now().hour)
    if hour>=13 and hour<15:
        speak("Good Morning!")

    elif hour>=15 and hour<18:
        speak("Good Afternoon!")   

    else:
        speak("Good Night!")  

    speak("I am Jarvis Sir. Please tell me how may I help you")       

def takeCommand():
    #It takes microphone input from the user and returns string output

    r = sr.Recognizer()
    with sr.Microphone() as source:
        print("Listening...")
        r.pause_threshold =1
        audio = r.listen(source)

    try:
        print("Recognizing...")    
        query = r.recognize_google(audio, language='en-ud')
        print(f"User said: {query}\n")

    except Exception as e:
        # print(e)    
        print("Say that again please...")  
        return "None"
    return query
def sendEmail(to, content):
    server = smtplib.SMTP('smtp.gmail.com', 587)
    server.ehlo()
    server.starttls()
    server.login('kizerks977@gmail.com', 'khizerkamran')
    server.sendmail('kizerks977@gmail.com', to, content)
    server.close() 

if __name__ == "__main__":
    wishMe()
    while True:
    # if 1:
        query = takeCommand().lower()
        if 'email' in query:
            try:
                speak("What should I say?")
                
                content = takeCommand()
                to = "kizerks977@gmail.com"    
                sendEmail(to, content)
                speak("Email has been sent!")
            except Exception as e:
                print(e)
                speak("Sorry my friend khizer bhai. I am not able to send this email")
        elif 'wikipedia' in query:
            speak('Searching Wikipedia...')
            query = query.replace("wikipedia", "")
            results = wikipedia.summary(query, sentences=2)
            speak("Wikipedia")
            print(results)
            speak(results)


        elif 'open youtube' in query:
            speak('opening youtube')
            webbrowser.open("https://www.youtube.com/")

        elif 'open stackoverflow' in query:
            speak('opening stackoverflow')
            webbrowser.open("https://stackoverflow.com/")
        elif 'open github' in query:
            speak('opening github')
            webbrowser.open("https://github.com/khizerkamran") 
        elif 'open good' in query:
            speak('opening good')
            webbrowser.open("https://i.pinimg.com/originals/6e/26/11/6e2611b0ced7a646e8db9d253b693599.gif")
        elif 'open utech' in query:
            speak('opening utech')
            webbrowser.open("https://www.utech-edu.com/")
        elif 'clock' in query:
            strTime = datetime.datetime.now().strftime("%H:%M:%S")    
            speak(f"time is  {strTime}")
        elif 'thank you' in query:
            speak('welcome sir it is my job')
            
        elif 'hi jarvis' in query:
            speak('Hi sir')
        elif 'bye jarvis'in query:
            speak('bye sir')
            
        elif 'what is your name' in query:
            speak('sir my name is jarvis')
        elif 'who created you'in query:
            speak('sir you created me Thanks sir')
        elif 'where you live'in query:
            speak('sir i live in computer window 10 pro 64bit')
