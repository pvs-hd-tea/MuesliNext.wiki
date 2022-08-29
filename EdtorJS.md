EditorJS is an open source block style webpage creator that we add as a react component to out WebAppGenerator. We use it to have an UI in which the user can create his page. What makes EditorJS so valuable is that each widget we use in EditorJS is also represented by a JSON Object that we save into a big JSON config file that represents our Webapp.

Using EditorJS you have multiple opportunities. You can either choose in a [big collection of existing implemented standard widgets](https://github.com/editor-js/awesome-editorjs) for EditorJS or you use the API provided by EditorJS to create your own additional custom widgets.

We created custom widgets to provide dynamic content on the created WebApp. After creating a connection to the database of the intutable project, the custom widgets should now contain the information about an entry a column or a row of a table in different ways. To achieve that we can implement EditorJS widgets very simple as classes that need to implement a `render` and a `save` method.

In the constructor we are provided with an data Object that contains the information about our widget saved in the config file we created to represent our WebApp. The `data` object in particular contains the information we decide to save about our Widget in the `save` function. The boolean `readOnly` is also essential for our usage of custom Widgets in EditorJS. If `readOnly` is false, we are in EditMode it should be editable what information the dynamic value contains. In case `readOnly == true` we render the WebApp for the enduser. 
 
```ts
constructor({ data, readOnly }: any) {
    this.readOnly = readOnly;
    this.data = {
        tableName: data.tableName !== undefined ? data.tableName : "",
    };
}
```
The `render` function now uses the data we got in the constructor and creates a UI component with it. Return a html component in this function and it will be rendered at the place of the widget. For the edit part it is also important to use event listeners here to keep track of changes made by the user to fields that should be saved as content of the widget. What we can also do here is create a new react environment for our widget and use react to implement it.

```ts
render() {
    this.wrapper = document.createElement("div");

    const onDataChange = (newData: DynamicValueWidgetData) => {
        this.data = {
            ...newData,
        };
    };
    const root = createRoot(this.wrapper);
    root.render(
        <React.StrictMode>
          <DynamicValueComponent
            onDataChange={onDataChange}
            initData={this.data}
            readOnly={this.readOnly}
          />
        </React.StrictMode>
    );

    return this.wrapper;
}
```

In the `save` function, we retrieve the changes made by the create of the WebApp during generation and save them into our json config file. It is given the block content of the html component representing our widget as a argument by the EditorJS api and should return a JSON object that will then be saved inside the json file. That can be done by using a data object that is updated over time through event listeners or by retrieving the data from the information inside the `blockContent` object.

```ts
save(blockContent: any) {
    if (!this.readOnly) {
        const tableNameInput = blockContent.querySelector("#tableNameInput");
        const columnNameInput = blockContent.querySelector("#columnNameInput");
        const entryKeyInput = blockContent.querySelector("#entryKeyInput");

        return {
            tableName: tableNameInput.value,
            columnName: columnNameInput.value,
            entryKey: entryKeyInput.value,
        };
    }
    return this.data;
}
``` 

The custom widgets we created are located in ./src/components/Widgets

There are also other special widget types of EditorJS we used like InlineWidgets and BlockTunes. To learn more about them you can read the [official EditorJS docu](https://editorjs.io/)
