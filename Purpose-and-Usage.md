# god-data npm package
The purpose of this package is to share data between React components without having to pass around properties. Every time you update one of the hooks it updates all uses of the hook. To use this package, use the following command.

`npm install god-data`

The usage is as follows:


```    
    import useGodData from 'god-data'
    
    const AComponent = () => {
        const [data, setData, getDataByKey, updateDataByKey] = useGodData({name: 'Robert', age: 48});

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
    const mydata = ['bible', 'cooking book', 'workout guide']; 
    
    useEffect(()=>{
        setData(mydata);
    }, []);


    return <>{data[0]}</>
```

Will return bible.
 
### getDataByKey
If the data is an object or array, will get the data by key.

`return <>{getDataByKey("name")}</>`

Or 

`return <>{getDataByKey(0)}</>`


### updateDataByKey

Will update the data by the given key.

`updateDataByKey("name", "Joyce")`


