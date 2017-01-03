#Pixiedust display() extensibility API

NOTE: what follows is just rough notes....

## display()
`display/__init__.py` => `def display(entity, **kwargs):` (line 39)

- `getSelectedHandler` method is required 
- `dataHandler` method is optional

To register yourself in `DisplayHandler` you need to create a class that inherits from `DisplayHandlerMeta`. To register as a handler, annotate with `@PixiedustDisplay`. In that class, override `getMenuInfo` and `newDisplayHandler`: 

### getMenuInfo
example: `display/table/__init__.py`

if it returns empty, that means you can't handle it
if you can handle it, return JSON that describes how to build a menu
- categoryId (unique)
- title (string)
- icon (image or fontawesome name)

### newDisplayHandler
return a class that inherits from Display
example: `display/table/display.py`

- implement `doRender`
  - get the entity: `entity = self.entity`
  - use Jinja2 to do `self._addHTMLTemplate('path to Jinja HTML file', entity)`
(Jinja HTML template file will be in `templates` directory)
  - optionally use `self._addScriptElement(URL, checkJSVar, callback=self.renderTemplate(js file in templates directory) )`

## charting

- subset of display
- doesn't work off entity. looks for handler then gets renderers
- renderer should extend a `...BaseDisplay` and annotates `@PixiedustRenderer` with id that matches something from `display/chart/__init__.py`
- implement `doRenderChart(self)`

## what is pixiedust
for PySpark
- Visualization
- Package management
- Cloud integration
- Scala bridge
- Embedded apps
- Spark progress monitor

