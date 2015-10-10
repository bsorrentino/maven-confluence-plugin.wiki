
### Format

#### strikethrough
``` ~~Mistaken text.~~ ```

#### bold
``` **This is bold** ```

### Links 

#### external link

``` [this is a link](https://github.com/bsorrentino/maven-confluence-plugin/wiki/Use-Markdown/) ```

### Image 

#### external image
`![alt](https://github.com/bsorrentino/..../raw/images/icon48.png "Title")`

#### confluence specific
`![ ](${pageTitle}^image-name.png )`

#### portable image (can be used for confluence and not)
`![${pageTitle}^image-name.png](.images/image-name.png "")`

### Code / Verbatim

#### code block
```
```xml
  <developers>
    <developer>
      <id>bsorrentino</id>
      <name>Bartolomeo Sorrentino</name>
      <email>bartolomeo.sorrentino@gmail.com</email>
    </developer>
  </developers>```
```

#### inline 
``` 
```this is inline```  
```

### table

```
| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |
```
