![image](https://user-images.githubusercontent.com/68697857/129316720-c47bd895-0027-4c32-9057-0c76cf007f81.png)
# Organization :
![N|CROSS](https://cross.ucsc.edu/images/cross-logo-wide.png) 
# Project: Proactive Data Containers - Ceph Rados Integration 
## Links To Work Done: I have worked Upon this Whole Project in my Forked [Repository](https://github.com/Mikeflames/pdc/tree/test)  and Created A single Pull Request [#42](https://github.com/hpc-io/pdc/pull/42) which Consists of All my Commits made.

# Proactive Data Containers (PDC)
[Proactive Data Containers](https://pdc.readthedocs.io/en/latest/#) (PDC) software provides an object-centric API and a runtime system with a set of data object management services. These services allow placing data in the memory and storage hierarchy, performing data movement asynchronously, and providing scalable metadata operations to find data objects. PDC revolutionizes how data is stored and accessed by using object-centric abstractions to represent data that moves in the high-performance computing (HPC) memory and storage subsystems. PDC manages extensive metadata to describe data objects to find desired data efficiently as well as to store information in the data objects.

**To Learn more About PDC visit [here](https://pdc.readthedocs.io/en/latest/#)**

# Abstract : 
The primary goal of the project was to extend PDC to store its objects in RADOS pools.PDC has pluggable storage mechanisms, and the RADOS object storage layer within Ceph is an ideal target for storing PDC objects. In this overall Integration, I have replaced POSIX - IO calls with rados calls to store and retrieve data from rados.


![image](https://user-images.githubusercontent.com/68697857/129322189-2d61555e-69bb-4004-8fec-57dab3912aa3.png)
###
I have Used the Librados Library of Ceph to Make a connection between PDC_Server and Rados in C language.
Also used Ceph Dashboard which helps us to know the overall status of the Cluster.
### ![image](https://user-images.githubusercontent.com/68697857/129323464-696c8724-75f6-457a-b210-19e53eee4c81.png)

***
# Goals status 
**S.no**|**Tasks**|**Status**
:-----:|:-----:|:-----:
 | | 
1|Connecting PDC server’s write and read operations with Ceph RADOS|Completed
2|Checkpointing PDC metadata on Ceph|Completed
3|Developing PDC commands to operate via Ceph|Completed
4|Manually testing PDC and LIBRADOS integration using PDC examples|Completed
5|Regression test of PDC with LIBRADOS integration|Completed
6|Documenting PDC integration w/ LIBRADOS APIs|Completed



# Features Description : 
### * For pdc_server data I have stored it in regions which Consists of Batches as objects ,where each batch object is of same size.So in rados data is stored in object id's starting from object name  like : " obj_id_reg_id_batch " . 
### * In pdc there are 3 dimensions so I have associated  'ndim 'as Extended attribute to object name with " obj_id_0_0 " with Batch : 0 .
### * Depending On the dimension, I have associated offset and size value as Extended Attribute to rados Objects.
## Example : For dimension = 3 , offset[0],offset[1],offset[2] and size[0],size[1],size[2] of region_global coming from pdc stored in Rados objects with name like : " obj_id _ reg_id _ batch " . Similiarily , one can find the same thing for dimension = 1 and 2.

***


# Main Features Which I have added to the Existing Codebase of PDC, links to the file will show the Changed files with Functions :
### * To establish a  connection of Ceph_Rados to the PDC_Server with change in [pdc_server.c](https://github.com/hpc-io/pdc/pull/42/files#diff-877c02e3c8e3485b223030644b5c07ffbdd12bdbd3060b9aaadcd94088a03912)
### * To write the PDC Server data in rados objects created a Function to meet the write Calls for different test cases of PDC.

```C
PDC_Server_rados_write(uint64_t obj_id, void *buf, uint64_t write_size, int ndim, uint64_t *offset,uint64_t *size, int o) :
```

**This function writes the data in 'buf' to rados objects whose names are created as "obj_id_reg_id_batch."Depending on the offset and size values of the global region of PDC, it stores the data in Rados objects inside the pool.**

### * To read the data back from rados objects and pass them to the PDC Server created a Function to meet the read Calls.

```C
PDC_Server_rados_read(uint64_t obj_id, void *buf, uint64_t *offset, uint64_t *size)
```

**This Function reads back the data from the rados objects for the desired call depending on the offset, size, and ndim Value and finally writes the data in buf, which is passed to the PDC Server.**
### * To store the metadata of PDC which are different types of Key-Value Pairs have written functions to meet the calls in [pdc_server_metadata.c](https://github.com/hpc-io/pdc/pull/42/files#diff-00c3a3a57ea490bbc0ef8393749e5def1233e2cb319e758f61b0a7244075b5a4)
### * To store different Parameters of the global region of the PDC Server which are offset,ndim, size.object_id,region_id used Extended Attributes to rados objects with Batch 0 of that particular region .
### * To meet the Special cases of Overlapping in PDC Server region for 1D,2D and 3D data created special conditions to read and Write on specific Rados objects depending on the parameters for a specific call in [pdc_server_data.c](https://github.com/Mikeflames/pdc/commit/df0d3efa74b8a0daaa314c14b07583726df1bce3)

***

# Regression Tests performed and Description about Some of the cases : 
### Basically in PDC there are 3 types of dimensions 1D,2D, and 3D, and based on dimension the some of the main tests related to each dimension are : 
### * [region_obj_map](https://github.com/Mikeflames/pdc/blob/stable/src/tests/region_obj_map.c) 
In this test, basically, there are two main calls, one is to write the data directly in the Rados object and the other is to read the full rados object and pass it to the PDC server.
For writing the data in rados objects I have Used rados_write_full() and to read the data back from objects used rados_read().
### * [region_obj_map_partial](https://github.com/Mikeflames/pdc/blob/stable/src/tests/region_obj_map_partial.c)
In this test, pdc_server writes the data in rados object and reads partially the data back from rados objects depending on the call of pdc_server.
### * [region_obj_map_overlap](https://github.com/Mikeflames/pdc/blob/stable/src/tests/region_obj_map_overlap.c)
This test is a complex one , where a special write condition is called when there is Overlapping in data.
### These are only for 1 Dimension , you can find similar tests for 2D and 3D [here](https://github.com/Mikeflames/pdc/tree/stable/src/tests)
### There are total of 100 tests which you can find [here](https://github.com/hpc-io/pdc/tree/stable/src/tests)

![image](https://user-images.githubusercontent.com/68697857/130246660-c8b81843-a2ee-4a3a-903c-90e244e05389.png)

***

Example : Running this command in bin directory : 
```
./run_test.sh ./region_obj_map
```
**For Large size objects like 1GB data is breaked into 100 mb objects stored in rados :**
![image](https://user-images.githubusercontent.com/68697857/129504259-61a117b1-4ed0-410a-9d44-e54e30640fef.png)
***
# Special Mention to Mentors
## In Completion of this Project there is a big hand of my Mentors which I want to thanks, they helped me in a lot of ways to overcome the Problems which I met while working on with this Project : 

* **Suren Byna**
* **Hojun Tang**
* **Qiao Kang**

# For Detailed Documentation visit [here](https://github.com/Mikeflames/pdc_ceph_files/blob/main/report.rst)
# Future Work 
I would be happy to continue on Contributing to the PDC project and would also explore some other ongoing projects.
# Conclusion : 
It was really an amazing experience for me to work for CROSS. Thanking the Community Initiative for exposing me to work on a real-life Research Project.
Also, Want to Convey Special Thanks to **Jayjeet**, who helped me in setting up with Cluster.
Thanks to the whole GSoC community to provide such an amazing environment to let me enjoy the coding for the whole summer.
# Contact 
* Email : **19uec076@lnmiit.ac.in**