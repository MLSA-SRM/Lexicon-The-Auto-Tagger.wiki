### API
<ul>
  <li>IDE: Visual Studio Code 1.43.2.0 and PowerShell 7.0.0-preview.2</li>
  <li>Language: Python 3.7</li>
  <li>Routing: Flask Micro-Web Framework</li>
  <li>Hosted: Heroku (through heroku-git CLI)</li>
  <li>Base URL: https://projecthigh.herokuapp.com/
</ul>
The API is built on the Flask micro-web framework capable of handling GET and POST requests. Currently, there are only 3 endpoints for the API which include:-
<ul>
<ul>
  <li>/, [GET]
   <ul>
    <li>Default API Endpoint</li>
    <li>Response: Response Message, Status</li>
   </ul>
  </li>
  <li>/RetPost, [POST]
   <ul>
    <li>Function: Checking POST request function with API</li>
    <li>Response: Response Message, Status</li>
   </ul>
  </li>
   <li>/extToModel, [POST]
   <ul>
    <li>POST Article data and predict/suggest appropriate tags</li>
    <li>Response: Response Message, Status, Suggested Tags</li>
   </ul>
  </li>
</ul>
</ul>

### Popup
<ul>
  <li>IDE: Visual Studio Code 1.43.2.0 and Chrome 80.0.3987.149</li>
  <li>Language: HTML5, CSS3, Javascript ECMAScript 2019</li>
  <li>Third-Party API: Chrome's Web API</li> 
</ul>
The actual browser Extension has a button which when clicked injects a script into the opened tab of the browser. It collects any 'h3' tags for the title (tuned for Medium.com) and 'p' tags for the text, and runs calls a Fetch operation (See <a href='https://developers.google.com/web/ilt/pwa/working-with-the-fetch-api'>Chrome Web API</a>) to POST the gathered data to the API. The API on receiving this data processes the text using the <a href='https://github.com/MSPC-Tech/Lexicon-The-Auto-Tagger/wiki/Text-Analysis'>Model</a> and responds with the appropriate tags. Since the injected script is running in the tab and not the popup itself, it sends a message, containing the array of tags, to the popup which then displays the tags.