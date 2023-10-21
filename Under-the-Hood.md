## How it works

### Global Variable and Hash Keys
This component uses a global variable to store all data that is sent via hooks. It stores any data sent in a multi-dimensional data object, similar to a hash. Each time you create a linked data set, using the second parameter, a new record is added to the hash object. 


```
    const [data, setData, updateAll] = useGodData(undefined, 'my-hash-key');
```

In the code below the variable "priv" becomes 'my-hash-key'. The variable "pd" is the private data area to which the data belongs, this contains a unique ID associated with the GodPrivateData tag. The variable "i" is just an array counter. The variable "id" is the unique ID associated with the hook, which never changes.

```
const updateRefresh = () =>{
        let len = goddata.private.instances[pd][priv].length;
        let found = false;
        for(let i = 0; i < len; i++){
            if(goddata.private.instances[pd][priv][i]['id'] === id){
                goddata.private.instances[pd][priv][i]['id'] = id;
                goddata.private.instances[pd][priv][i]['fn'] = refresh;
                found = true;
                break;
            }
        }
        if(!found) {
            goddata.private.instances[pd][priv].push({id: id, fn: refresh});
        }
    }
```

### Private Data 
To prevent data modification within the library, private data sets can be created by wrapping them with the GodPrivateData tag.

```
return <GodPrivateData><PrivateComponentsOrApp /></GodPrivateData>

```

This tag prevents standard javascript calls using the library for accessing the data contained in the tag. The data is not "safe" however, it can still be accessed using developer tools in a web browser. It is just protected from internal programmatic access. Whenever you create a component using the library it should be wrapped in a GodPrivateData tag, in-case other people or components use the same library. This is because a standard one-page app, that shares the component, also shares the data area. 

```
Your Component
---------------

const ActualWork = () => {
    const [data, setData, updateAll] = useGodData({type: "Apache", name: "Warbird", model: "1.2"}, 'helicopter');


    return <View>I fly an {data["type"]} <Text onPress={()=>{ 
        if(data){
           let temp = {...data};
           temp['model'] = (temp['model'] * 1) + 0.1;
           setData(temp);
        }

     }}>Update</Text></View>
}

const MyComponent = () =>{
    //ensure no calls are made to useGodData() in the root element.

   return <GodPrivateData><ActualWork /></GodPrivateData>

}


export default MyComponent

The App
-------

import MyComponent from 'flights';

const App = () => {
    return <GodPrivateData><AppWorker /></GodPrivateData>
}

const AppWorker = () => {
    //because MyComponent was created with a <GodPrivateData> tag this following code can not access its data, even though the component
    //being used uses the same linked area or hash key. Any changes here will not affect the component we have installed.

    const [data, setData, updateAll] = useGodData([{video: "YouTube", type: "Nuts"}], 'helicopter');


    return <MyComponent />
}


```
### Possible Problem with Private Data 

***

**Note: This security feature has been tested under many scenarios and works efficiently in most cases. However, we are still not convinced it will work in all circumstances. There may be async conditions under which react may cause key corruption. Because this component is still in the early stages of development if you notice variables dropping out of scope, i.e. not being updated when they should, it may be due to our poor understanding of React updating methods.**

***

To demonstrate this I have included the code as of version 1.6.6 that keeps track of the hash keys.

```
   export const GodPrivateData = ({children}) =>{
    //create a unique id for the Private data, used as the primary hash key. Ensure it does not change by adding it to a state variable.
    const [id, setId] = useState(Date.now().toString(36) + Math.random().toString(36).substring(2));
    
    //record the last hash key of higher level components so it can be remembered after we exit the private area 
    goddata.private.privateDataLastId.push(goddata.private.privateDataLast);
    
    //push the id of the private area into the variable used to remember the hash key
    goddata.private.privateDataId.push(id);
    //set the current hash that should be used in all child components to identify the private area
    goddata.private.privateDataLast = id;

    //populate the component with its children followed by a closing tag that wraps up the operation
    return React.createElement(React.Fragment, {}, children, React.createElement(GodEndPrivateData, {}));
}

//this is the closing tag that wraps up the operation
const GodEndPrivateData = () => {

    //remove the id from the area that remembers what hash we need to use in child components
    goddata.private.privateDataId.pop();

    //if we have poped off the default area we need to add it back on.
    if(goddata.private.privateDataId.length === 0){

        goddata.private.privateDataId = ['default'];
    }
    
    //get the last id that was used for private data areas incase we have further child components in teh tree.
    goddata.private.privateDataLast = goddata.private.privateDataLastId.pop();

    //if we have poped off the default area add it back on
    if(goddata.private.privateDataLastId.length === 0){
        goddata.private.privateDataLastId = ['default'];
    }

    
    return React.createElement(React.Fragment, {});
}
```

Although React appears to traverse the tree in a way that this code functions. There may be edge cases where it will fail. If there is a failure components will likely suddenly appear in the default data hash.

### How Hooks are updated
Every time a hook is run in code, we record its update function in an array. We list all hooks that need to be updated this way. When we need an update of all our hooks we traverse the array, and call the update function for the hook. This causes a rerender of any instate hooks. The method of doing this is really simple.

```
    //the variable used to force update of hooks
    const [counter, setCounter] = useState(-1);

   //update all the refresh functions to use the current instance of the component that is in state.
   const updateRefresh = () =>{
        let len = goddata.private.instances[pd][priv].length;
        let found = false;
        for(let i = 0; i < len; i++){
            if(goddata.private.instances[pd][priv][i]['id'] === id){
                goddata.private.instances[pd][priv][i]['id'] = id;
                goddata.private.instances[pd][priv][i]['fn'] = refresh;
                found = true;
                break;
            }
        }
        if(!found) {
            goddata.private.instances[pd][priv].push({id: id, fn: refresh});
        }
    }

   //when needed fire of all the in-state components functions
   const updateAll = () =>{

        goddata.private.instances[pd][priv] = goddata.private.instances[pd][priv].filter((val)=>{
            if(typeof val['fn'] === 'function'){
                return true;
            }
            return false;
        });
        goddata.private.instances[pd][priv].map((val)=>{
            if(typeof val['fn'] === 'function'){
                val['fn']();
                return true;
            }
            return false;
        })
    }

    //this is the function we call to reload the hook
    const refresh = () =>{
        if(counter > 1000){
            goddata.private.counter = 0;
            setCounter(0);

        } else {
            goddata.private.counter++;
            setCounter(Math.ceil(goddata.private.counter));
        }
    }

    updateRefresh();

    return [goddata.private.data[pd][priv], update, updateAll];

```

So that is it. If you wish to see how the code keeps track of hashes and ids, see the full code. In our repo. 

### Memory Usage

When a component is deleted that contains hooks, we remove its reference global from memory. Because components are created and destroyed often this tidy-up is done to ensure no memory leak occurs.

This component may appear memory intensive, but that is just because it stores any data you give it. As you add to it memory usage increases, when you delete from it (by replacing data) memory is freed.

Any memory leaks should be minimal, certainly not enough to crash the app. However, if you do find irregular behavior be sure to let us know.
