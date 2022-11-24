# UVM
## uvm_object
<img width="478" alt="object" src="https://user-images.githubusercontent.com/110509375/200478975-7da02efe-3bfd-4ef2-a2a9-7c39efc1b557.png">

## uvm_report_object
<img width="957" alt="uvm_report_object" src="https://user-images.githubusercontent.com/110509375/200479073-5d014c09-21b6-480b-987b-3cbe889fa12f.png">  

Default verbosity level:`UVM_MEDIUM`
UVM_NONE:0;
UVM_LOW:100
UVM_MEDIUM:200
UVM_HIGH:300
UVM_FULL:400
UVM_DEBUG:500

1.get_report_verbosity_level
here we get the verbosity level as medium.

`uvm_top.get_report_verbosity_level`

2.set_report_verbosity_level
If we want tpo change the verbosity from the medium we can change it by using set_report_verbosity_level

`uvm_top.set_report_verbosity_level(UVM_verbositylevel)`

eg:`uvm_top.set_report_verbosity_level(UVM_HIGH)`

## Stimulus generation

**Sequence_item flow**

|S.No. | Sequence | Driver
-- | -- | --
|1. | Wait for the request from the driver | Send the request to get the sequence item.
|2. | Generate the transaction(sequence item) | Wait for the sequence item.
|3. | Gives the sequence item to the driver | Drives the sequence item to DUT.
|4. | Wait for acknowledgement or response | Send the acknowledgement or response

