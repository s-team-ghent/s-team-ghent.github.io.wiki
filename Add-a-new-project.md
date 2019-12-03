(You can also use a Python script to do this procedure, but make sure you run it from the website's root directory. So `python helper-scripts/create_project.py` and pass an absolute path to your thumb.jpg file when asked)

To create a new project you have to do the following things
1. **Update the settings.yml file**:in `_data/settings.yml` add a new entry under the `projects` key, an entry looks like this
```
- file: projects/SPOTT.html
  folder: SPOTT
  lead_researcher: krishnaku
  name: SPOTT
  other_researchers:
  - stevenvs
```
Make sure you do the following:
* Write your project folder in CAPITALS
* Make sure the researcher initials correspond with the ones in `_data/authors.yml`

2. **Create a new img placeholder** : create a folder in `assets/img/` and name it after your project (in capitals). e.g. `/assets/img/SPOTT`
3. **Add a file `thumb.jpg` in this previously created folder**: this will be the image that is shown on the main page, so make sure it is nicely representing the project
4. **Create a markdown file in the `projects` directory**: name it the same as the `file` value in your settings file but change `.html` to `.md` (e.g. `projects/SPOTT.md` , mind the capitals)
5. **The markdown file has a fixed structure**: the best way to get it correct is to just copy the contents of an already existing md file under projects and fill it with the right content for your project.