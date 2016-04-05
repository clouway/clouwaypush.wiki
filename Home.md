Welcome to the clouwaypush wiki!

### Documentation

  **Server-side setting-up**  
  
  

  1)  Add clouwaypush-2.0.jar to the project classpath.  
  
  *If you use IntellijIdea:  
  -create lib folder /if such do not exists/  
  -paste the jar file in it  
  -right click on it and choose `add as library`  
  
  
  2)  In the Guice module add the next lines:  
```java
    int subscriptionsRenewTimeInMinutes = 10;
    install(new PushChannelModule(subscriptionsRenewTimeInMinutes, GsonPushEventSerializer.class));
```  
  
  
  3)  Now lets create our example classes   
  Our Data Transfer Object - DTO   
```java
class LanguageDto {

  public String id;
  public Boolean isActive;

  @SuppressWarnings("unused")
  public LanguageDto() {
  }

  public LanguageDto(String id, Boolean isActive) {
    this.id = id;
    this.isActive = isActive;
  }
}
```

The PUSH EVENT:
```java
public class LanguageAddedPushEvent extends PushEvent{
  private final LanguageDto language;

  protected LanguageAddedPushEvent(String key, LanguageDto language) {
    super(key);
    this.language = language;
  }
}
```  

And finally lets say the REST SERVICE where we are going to create the Push Event
```java
  @Post
  public Reply<?> add(Request request) {

    String languageName = request.param("languageName");

    Language language = new Language(languageName, false);

    repository.add(language);
    pushService.get().pushEvent(new LanguageAddedPushEvent("RegisteredLanguage", new LanguageDto(languageName, false)));

    return Reply.saying().ok();
  }
```

Bang! Everything is done. Easy isn't it?
Now time to go to the frontend part...

**Frontend setting-up**
  
  
1)  First of course it add the needed library to our vendors folder:  
`bower install clouway/clouwaypush#master --save-dev`
  
  
2)  Add it to build-config.js in js vendor-files section: 
`'vendor/clouwaypush/frontend/dist/clouwaypush.js',`  
  
or like a script in index.html:
```javascript   
<script type="text/javascript" src="vendor/clouwaypush/frontend/dist/clouwaypush.js"></script>
```
  be careful with absolute and relative paths :smile: 
  
3) As we mentioned index.html has to do one more thing here. Add one more line:  
```javascript  
<script type="text/javascript" src="/_ah/channel/jsapi"></script>
```
If intrested why it is needed here is some more information:
https://cloud.google.com/appengine/docs/java/channel/javascript

4)  Last step - attach the handler in the controller:

There are five simple parts.

- add the module
```javascript
angular.module('ourApp.languages', [
    'clouway-push',
  ])
```

- inject the `pushApi` service in out controller
```javascript
.controller('LanguagesCtrl', function LanguagesCtrl($scope, pushApi) {
```

- create the handler  
```javascript  
    var registeredLanguageHandler = pushApi.bulkBind('RegisteredLanguage', function (data) {

      var language = data.language;
      // add the new element to the list and sort it
      $scope.langs.push({id: language.id, isActive: language.isActive});
      $scope.langs.sort(comparator);
    });
```


- flush  
```javascript
pushApi.flushBulkBind();
```

- free the resources after leave the controller
```javascript
    // Cleaning up the push event bindings when the page is changed($scope is destroyed).
    $scope.$on('$destroy', function (event) {
      pushApi.unbind('RegisteredLanguage', registeredLanguageHandler);
    });
```

Done! Easy to set up and use.   

For extra information check workflow chart
* [Subscribe for event](Subscribe-for-event)

