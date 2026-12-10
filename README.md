# MI-349-CSS Framworks

Lab: CSS Framworks

## Features

- Makes a Reddit 404 page with the Tailwind CSS framework
- Tilted text and image for fun visual 
- Button that does nothing, but would go to the reddit homepage if official 
- Centered content  
- Origional design prompt screenshot inside Images folder
- Generated static Tailwind CSS (built from input.css) for netlify deployment 

## Styling

**Font**: Verdana (local file in Fonts folder)
**Colors**: #0E1113, #E4EAED,  #FF4500,  #8FA4AF

## AI Usage 

I had trouble with tailwind loading on the netlify deployment so I asked Claude, "I have this site in a git repo connected to a deployed netlify site. The tailwind css is loading when I open the site locally, but when I go to the deployed netlify site the tailwind is not loading and it uses the base style.css. How can I make my website show the tailwind css as intended?" I also uploaded my html and css files so it could know what was already there. 
6 step result:
1: install Node.js through windows cmd prompt
2: run npm init -y and npm install -D tailwindcss@3.4.17 in project folder to create the .json files
3: created the tailwind.config.js file
4: created the input.css file
5: run npx tailwindcss -i ./input.css -o ./tailwind.css --minify to build the static tailwind.css
6: set proper references in index.html