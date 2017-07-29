# Regx Library to ease regular expression implementation

Regular expression methods and implementations

* regx.text({check:val,include:['+','*'],exclude:'%',case:'ignore',whitespace:false}); regx.text(val);
* regx.number({check:val,startingdecimal:true, integer:{length:3},decimals:{length:2,optional:true},sign:{show:true,optional:true},currency:{sign:'$',optional:true},brackets:{show:true,optional:true}}); regx.number(val);
* regx.mac({check:val,delimiter:[]}); regx.mac(value)
* regx.email({check:val,identifier:{has:[],include:{elements:[],optional:true},exclude:{elements:[],optional:true}},domain:{name:'gmail'},tld:{type:['com','co']}}); regx.email(value)
* regx.replace({check:'',having:{custom:''}});

## Regular Expression custom methods can be used to pass multiple values in array object or a literal if it is only one value
