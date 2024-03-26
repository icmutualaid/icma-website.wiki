Here is an outline of the file structure you need to know about in order to contribute:

```
icma-website/
  blog/             source code for the app
    static/         static files, like CSS
    templates/      HTML templates
  tests/            source code for automated tests
```

The `instance/` directory will appear when you run the project. This is where the app creates a database to hold users and blog posts. It won't and shouldn't be added to your commits.

Other junk like `.venv/`, `__pycache__/`, `.git/`, `htmlcov/`, etc. will appear as you work on the project. They won't and shouldn't be added to your commits.