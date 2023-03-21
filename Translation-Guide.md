To edit translations, download VS Code [here](https://code.visualstudio.com/download)

Open command prompt, then navigate to the project directory and update/open the files by entering the following commands in order:
```
cd~
cd db_prototype_v2
git pull
code .
```

Translation files can be found in the config/locales folder of the project

<img width="223" alt="Screenshot 2023-03-21 at 23 54 46" src="https://user-images.githubusercontent.com/100023145/226648493-ecf94ab4-53f4-4df4-8d7a-dd8351b2ecc9.png">

Brett should give you a folder to translate, the file you want is the ja.yml inside that folder. It will looks something like this:

<img width="535" alt="Screenshot 2023-03-22 at 0 19 31" src="https://user-images.githubusercontent.com/100023145/226653406-9b04ee4f-2129-460b-9b37-68060ccfe819.png">


Hopefully the blue text will all be there, with either blank quote marks (like "") or temporary text. All you will need to do is fill in the space between the quotation marks with the translation.

The blue text is the general idea of what the translation should mean. If you need a more lengthy example, look at the corresponding en.yml in the folder. 

If there's nothing useful there or its still not enough context, go back to the command prompt and type `rails s` then hit enter. 
- Then open your browser and go to [http://localhost:3000/](http://localhost:3000/). 
- Finally, log in to the app using the credentials Brett provided and find the page you're translating to see see the text in context. 
  - You can switch languages by changing the /en/ in the URL to /ja/ and hitting enter.

Here is the URL for the English version of the Profile page
<img width="1321" alt="Screenshot 2023-03-22 at 0 32 52" src="https://user-images.githubusercontent.com/100023145/226657903-76d69220-06d0-4499-8093-26687ced0913.png">


And here is the Japanese version URL. Note the text telling you a translation is missing, this will often (but not always) appear when there's not a translation for that text. The dot separated text after "translation missing: " tells you exactly where in the .yml file the translation should be. For example is this file there should be a translation for school under the ja, then users, then show headings.

<img width="1321" alt="Screenshot 2023-03-22 at 0 35 12" src="https://user-images.githubusercontent.com/100023145/226659077-230ed8cd-9652-4e42-b88b-beef32224b25.png">

Once you're happy with the translations for a file, you can send it to be combined into the main project by going to the vertical bar on the left of VS Code and clicking this icon.

<img width="52" alt="Screenshot 2023-03-22 at 0 40 19" src="https://user-images.githubusercontent.com/100023145/226659871-b21b36b0-7c26-4cd3-a9e8-0bc08790de6b.png">

You will see this box asking for a message, just type "translated *name of folder the file is in here*" and hit the yellow commit button below. After a second, it should change to a button saying "sync changes" or "push changes". Hit it once again and you're done!


<img width="309" alt="Screenshot 2023-03-22 at 0 44 08" src="https://user-images.githubusercontent.com/100023145/226661864-9f90b040-fc8c-4bbd-99c0-e89089d55b2c.png">

Thanks again for the help!
