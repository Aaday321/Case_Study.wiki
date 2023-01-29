

Welcome to the Case_Study wiki!


![Case Study Notes (1)](https://user-images.githubusercontent.com/52022080/215354247-26a18345-98c6-4b2f-8795-4137c944264d.jpg)
***
![Case Study Notes](https://user-images.githubusercontent.com/52022080/215354273-d116b3ce-6bd0-4e84-a778-0e0846522f48.png)
***
![Case Study Notes (2)](https://user-images.githubusercontent.com/52022080/215354279-00516436-2f0b-406a-8aee-9ec3a8608a98.jpg)
***
![Case Study Notes (1)](https://user-images.githubusercontent.com/52022080/215354303-bbfde868-3bed-4829-a672-d3096461b554.png)
***
![Case Study Notes (2)](https://user-images.githubusercontent.com/52022080/215354316-f91385c1-a7ae-425b-a4bf-c3662f7b8f39.png)

***

<pre>
<code class="language-javascript">

    const [ lookUpTable, setLookUpTable ] = useState({}); //Key value pairs of years and their ids
    const [ dataNeedsRefresh, setDataNeedsRefresh ] = useState(false);
    const [ lastChecked, setLastChecked ] = useState(Date.now());
    const GENERAL_PAYMENT_IDENTIFIER = 'd2d239e8-05e9-515d-978c-69b34af232da';
    const MAIN_END_POINT = 'https://openpaymentsdata.cms.gov/api/1/metastore/schemas/dataset/items?show-reference-ids';

    const create_Key_Value_Pairs_Connecting_A_Year_To_Its_ID = responseData => { //This is the identifier of the the General Payment data
      const generalPayments = responseData.filter(i=>i.theme[0].identifier == GENERAL_PAYMENT_IDENTIFIER); //Filter to keep only the General Payment data
      const years = generalPayments.map(i=>Number(i.title.split(' ')[0])); //Grab the years from the General Payment Data
      const identifiers = generalPayments.map(i=>i.identifier); //Grab only the identifiers from the General Payment Data
      const table = {};
      for(let i=0; i<identifiers.length; i++) table[years[i]] = identifiers[i]; //Creates table that looks like: {"2015":"ID_STRING", "2016", "ID_STRING"}
      return table;
    }

    //get the latest datasets on initial load
    useEffect(()=>{axios.get(MAIN_END_POINT)
      .then(r=>setLookUpTable(create_Key_Value_Pairs_Connecting_A_Year_To_Its_ID(r.data)))},[]);

    //Checks if any data from any year has been modified
    useEffect(function(){    
      setInterval(async function(){
        let response = await axios.get(MAIN_END_POINT); 
        response = response.data.filter(i=>i.theme[0].identifier == GENERAL_PAYMENT_IDENTIFIER);
        for(let i of response) if(Date.parse(i['%modified']) > lastChecked)setDataNeedsRefresh(true);
        setLastChecked(Date.now())
      },1_000_000) //16.6 Minutes
    },[])
</code>
</pre>
***


![Case Study Notes (4)](https://user-images.githubusercontent.com/52022080/215354340-0aafaaa0-a77c-456e-b7c2-73ed90f4530e.png)
***
![Case Study Notes (5)](https://user-images.githubusercontent.com/52022080/215354359-254ebe8a-b9fb-42f8-91c9-13c42d53f072.png)
***
![Case Study Notes (6)](https://user-images.githubusercontent.com/52022080/215354369-8eaf08fc-ebb3-4e72-a148-4b1ba8137b13.png)
***
![Case Study Notes (7)](https://user-images.githubusercontent.com/52022080/215354377-d9e91b3d-0a21-499f-8a1b-a3a9d40ec7ab.png)
***
![Case Study Notes (8)](https://user-images.githubusercontent.com/52022080/215354392-d6bf369c-13f4-4c13-b0dc-7e40efe98f6d.png)
***
![Case Study Notes (9)](https://user-images.githubusercontent.com/52022080/215354409-27ead617-bba6-4d8a-81c7-d499705a817c.png)
***
![Case Study Notes (10)](https://user-images.githubusercontent.com/52022080/215354421-c001dc11-702f-428b-8d50-1636f297fec2.png)
***
![Case Study Notes (11)](https://user-images.githubusercontent.com/52022080/215354426-526d8a37-8ef9-4b40-b005-f060f0611baa.png)
***
![Case Study Notes (12)](https://user-images.githubusercontent.com/52022080/215354441-048def65-3308-4dd2-bacd-83a2310caa18.png)
***
![Case Study Notes (13)](https://user-images.githubusercontent.com/52022080/215354451-896199e1-dac9-4c02-8755-8ac45b11483f.png)
***
![Case Study Notes (14)](https://user-images.githubusercontent.com/52022080/215354457-ed91de77-2184-44d4-b34f-cf351beb42dc.png)

![Case Study Notes (16)](https://user-images.githubusercontent.com/52022080/215354482-eb66ef38-e43d-417c-97f4-cdf342fe82d7.png)
***
![Case Study Notes (15)](https://user-images.githubusercontent.com/52022080/215354467-640fc312-5ab9-4f67-8c47-c2763744491b.png)
***
![Case Study Notes (16)](https://user-images.githubusercontent.com/52022080/215354523-3be5d951-aeef-405f-836d-d2cc431c6b69.png)
***
![Case Study Notes (17)](https://user-images.githubusercontent.com/52022080/215354535-f3509714-ecc6-4819-b80b-7b99edb0abec.png)
***
![Case Study Notes (18)](https://user-images.githubusercontent.com/52022080/215354548-62f9fc22-a32a-4f7f-b8eb-69ea4db339ac.png)
***
![Case Study Notes (19)](https://user-images.githubusercontent.com/52022080/215354559-8f615ac5-d047-4908-86ca-c9c97c83dfdf.png)
***

![Case Study Notes (21)](https://user-images.githubusercontent.com/52022080/215355373-07875c65-5430-452f-b837-23f23c5b4a49.png)
