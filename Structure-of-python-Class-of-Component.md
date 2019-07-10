## Python Classes are to be created inside the OMChem folder.

### Here is Boiler plate code for any python class to be written:

**Start a class with its name**

`Class Class_name():
`

**Now Inside constructor there are two cases:-**

1. When the unit operation is something which extends(if thermopackage is needed)

`def __init__(name=('name',count))`

2. When the unit operation nothing extends

`def __init__(name='name')`

**Now inside Constructor the parameters are according to the component.**
But the following are the mandatory parameters:-

`self.type,self.name,self.type
`
**Next method of the class is modesList() that returns the list of modes:-**

for e.g:-

```
def modesList(self):
    return ["PT","PH","PVF","TVF","PS"]  
```
**Next method is paramgetter() that take mode as input parameter and **
**returns a dict of all the input parameters needed for that component.**

for e.g:-

```
def paramgetter(self,mode):
        dict = {}
        if(mode=="PT"):
            self.mode1 = 'P'
            self.mode2 = 'T'
            dict = {self.mode2:None,self.mode1:None,"CompMolFrac":None,"MolFlow":None,"thermoPackage":None}
        elif(mode=="PH"):
            self.mode1 = 'P'
            self.mode2 = 'phasMolEnth[1]'
            dict = {self.mode1:None,self.mode2:None,"CompMolFrac":None,"MolFlow":None,"thermoPackage":None}
        elif(mode=="PVF"):
            self.mode1 = 'P'
            self.mode2 = 'vapPhasMolFrac'
            dict = {self.mode1:None,self.mode2:None,"CompMolFrac":None,"MolFlow":None,"thermoPackage":None}
        elif(mode=="TVF"):
            self.mode1 = 'T'
            self.mode2 = 'vapPhasMolFrac'
            dict = {self.mode1:None,self.mode2:None,"CompMolFrac":None,"MolFlow":None,"thermoPackage":None}
        elif(mode=="PS"):
            self.mode1 = 'P'
            self.mode2 = 'phasMolEntr[1]'
            dict = {self.mode1:None,self.mode2:None,"CompMolFrac":None,"MolFlow":None,"thermoPackage":None}
        
        return dict
```
In case of component without mode so set mode parameter as equal to None.

**Next method is paramsetter() that takes a dict as input parameter it sets all the attributes of the class with this dictionary**

for e.g:-

```
def paramsetter(self,dict):
        self.mode1val = dict[self.mode1]
        self.mode2val = dict[self.mode2]
        self.MolFlow = dict['MolFlow']
        self.CompMolFrac = dict['CompMolFrac'].split(",")
        self.thermoPackage = dict['thermoPackage']
```

**All the unitOp other than MatStm will have connect() method in their classes that takes inputStm and Outputstm as input parameters**

for e.g:-

```
def connect(self,InputStms = None,OutputStms = None):
        self.InputStms = InputStms
        self.OutputStms = OutputStms
```

**Next method that is to be written in all the classes is OM_Flowsheet_Init() that takes addedcomp as input parameters**

for e.g:-
```
def OM_Flowsheet_Init(self, addedcomp):
        self.OM_data_init = ''
        comp_count = len(addedcomp)
        self.OM_data_init = self.OM_data_init + (
        "Simulator.Unit_Operations.Mixer " + self.name + "(NOC = " + str(comp_count))
        self.OM_data_init = self.OM_data_init + (",comp = {")
        comp = str(addedcomp).strip('[').strip(']')
        comp = comp.replace("'", "")
        self.OM_data_init = self.OM_data_init + comp + ("},")
        self.OM_data_init = self.OM_data_init + ("outPress = \""+self.Pcal+"\",NI=" + str(self.NOI) + ");\n")
        return self.OM_data_init
```

In case of the uniOp that extends or uses thermopackage need to add some lines of extends in the above example .You can saw that in MatStm class for better idea.

**Next method to be written is OM_Flowsheet_Eqn() that takes addedcomp as input parameters**

for e.g:-

```
def OM_Flowsheet_Eqn(self, addedcomp):
        self.OM_data_eqn = ''
        comp_count = len(addedcomp)
        strcount = 1
        for strm in self.InputStms:
            self.OM_data_eqn = self.OM_data_eqn + (
            'connect(' + strm.name + '.outlet,' + self.name + '.inlet[' + str(strcount) + ']);\n')
            strcount += 1
        self.OM_data_eqn = self.OM_data_eqn + ('connect(' + self.name + '.outlet,' + self.OutputStms[0].name + '.inlet);\n')
        return self.OM_data_eqn
```

**Note:-**
All the above mentioned is mandatory(unless specifically mentioned) boilerplate code .This code and methods is to be written in python class of component.Any other code or methods can be added if necessary for any specific req. of component.