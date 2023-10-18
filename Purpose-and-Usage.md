# god-data npm package
The purpose of this package is to share data between React components without having to pass around properties. Every time you update one of the hooks it updates all uses of the hook. 


```
    import useGodData from 'god-data'

    const ComponentA = () => {
        const [data, setData] = useGodData({name: "Robert", type: "person"}, 'living');

        return <>{data['type']}</>
    }

    const ComponentB = () => {
        const [data, setData] = useGodData(undefined, 'living');
        useEffect(()=>{
           setData({name: "Jesus", type: "God" });
        },[]);

        return <>Hi there {data['name']}</>;
    }

     return <><ComponentA /><ComponentB /></>;

```

The above will output <><>God</> <>Hi there Jesus</></>. The components share the references from the hook useGodData(). In this way, we are sharing one data reference between components. No matter where they are in the component tree each instance of useGodData() will share the same data. When one is updated all are.



## Installation

To use this package, use the following command.

`npm install god-data`

The usage is as follows:


```    
    import useGodData from 'god-data'
    
    const AComponent = () => {
        const [data, setData, updateAll, getDataByKey, updateDataByKey, deleteDataByKey] = useGodData({name: 'Robert', age: 48}, 'a-unique-key-to-protect-data');

        useEffect(()=> {
        
            //replace all data in object
            setData({name: 'Allan', age: 46});
        
            //replace data by key
            updateDataByKey("age", 32);
        }, []);

        return <>{typeof data['name'] !== 'undefined' ? data['name] + ' ' + getDataByKey('age'): ''}</>;
    
    }
```


The above will return <>Allan 32</>

## Features

### data
Returns the data you have stored.

### setData
Sets the data in the hook to the data you provide as a parameter.


```    
    const [data, setData] = useGodData();
    
    useEffect(()=>{
        const mydata = ['bible', 'cooking book', 'workout guide']; 
        setData(mydata);
    }, []);


    return <>{data[0]}</>
```

Will return bible.

### updateAll

Force a refresh of all components after a non-updating call.

```
class Test {

    item = {};

    get = (i) =>{
        return this.item[i];
    }

    set = (k, i) =>{
        this.item[k] = i;
    }
}

const Component = ({someprop}) =>

const [data, setData, updateAll] = useGodData(new Test());

    useEffect(()=>{
   
       //does not cause state change. Local to object only.
       data.set("name", someprop);

       //push the change to all hooks
       updateAll();
   }, [someprop]);

}

```
 
### getDataByKey
If the data is an object or array, will get the data by key.

`return <>{getDataByKey("name")}</>`

Or 

`return <>{getDataByKey(0)}</>`


### updateDataByKey

Will update the data by the given key.

`updateDataByKey("name", "Joyce")`

### deleteDataByKey

Will delete a value from the stored data by key.

`deleteDataByKey("name")` 

## Private Data Sets

To create a private data area, add a unique key as the second parameter. This enables you to hide data from other components. Private data sets are useful if you expect this component to be used by others in a project. Use a unique key that no one else is likely to use.

```
    //creates a data area called people separate from other data
    const [data, setData] = useGodData({name: "Robert", type: "person"}, 'people'); 
    
    //creates a data area called animals separate from other data but adds nothing to the store initially.
    const [data1, setData1] = useGodData(undefined, 'animals'); 
    
    //creates a data area called plants separate from other data
    const [data2, setData2] = useGodData({name: "Fern", type: "plant"}, 'plants'); 

    //uses the default data area
    const [data3, setData3] = useGodData({name: "Fern", type: "plant"}); 

```

## Limitations and Know Issues

The hook will not always return a new reference, e.g. in the case of updateAll call being used. This can result in watching functions (like useEffect with parameters) failing. The following code will fail to call the function doSomeOperationOnUpdate() even though the data variable will change state.

```
    const [data, setData, updateAll] = useGodData(new Test(), 'test');

    useEffect(()=>{
   
       //does not cause state change. Local to object only.
       data.set("name", someprop);

       //push the change to all hooks
       updateAll();
   }, [someprop]);

   useEffect(()=> {
        doSomeOperationOnUpdate();
   }, [data]);

    const doSomeOperationOnUpdate = () => {
        //do work
    }

}
```
