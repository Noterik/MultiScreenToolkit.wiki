# Screen Properties

Screen properties allow a developer to save screen specific data. By default these variables are not persistent (they will not be retrieved when restoring the screen), however they can be made persistent by using the HTML5Application.addToRecoveryList() method. Please check chapter(?) for more information on HTML5Application.addToRecoveryList().

## Storing data

Data can be stored by using the Screen.setProperty(String key, Object value) method. 

**Example: Storing searchword**

`s.setProperty("searchword", "cars");`

Data stored with s.setProperty(String key, Object value) will be saved in the current screen state, if the screen is destroyed and restored, it will not retrieve the data for this property during restoration. 

## Retrieving data

**Example: Retrieving searchword**

`String s = (String) s.getProperty("searchword");`

You will have to remember yourself what type of data your variable was, and cast the value into the correct data type (in this case String). 

**Example: Storing and retrieving a more complex datastructure**

    //Create new HashMap that contains usercolors
    Map<String, String> userColors = new HashMap<String, String>();
    //Lets add some data
    userColors.put("pete", "#54IKF4");
    userColors.put("anne", "#62FFI1");

    //Save the HashMap to the screen
    s.setProperty("userColors", userColors);

    //Lets retrieve the userColors
    userColors = (HashMap<String, String>) s.getProperty("userColors");

### Storing user credentials

UserStorageApplication.java <extends HTML5Application>



 