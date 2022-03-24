# Used sources

## Dutch rhyming API
I used Fonolog's ['Rijmwoordenboek'](https://github.com/fonolog/rijmwoordenboek). 

The words and phonetic transcriptions that this rhyming dictionary uses are from the [CELEX database](http://celex.mpi.nl/).
As Fonolog states 
>'This means that the list is not completely up to date with respect to the current wordstock or the orthography, but it comes close enough.'


## Speech API tutorial:
I used this tutorial to make the webspeech API work, I split the example that was explained here into seperate textareas.
These areas became the first and second form text fields, with their own recording button and continue button.
I didn't use parts of this tutorial that were related to saving notes, as these form fields were processed individually.

[Coding shiksha's speech to text note app](https://codingshiksha.com/javascript/javascript-speech-to-text-notes-app-using-web-speech-api-full-project/)

## Azure deployment
For my deployment of the application I used the Microsoft quickstart for [Flask applications](https://docs.microsoft.com/en-us/azure/app-service/quickstart-python?tabs=flask%2Cwindows%2Cazure-portal%2Cterminal-bash%2Cvscode-deploy%2Cdeploy-instructions-azportal%2Cdeploy-instructions-zip-azcli) during which I used Postman for sending the files.