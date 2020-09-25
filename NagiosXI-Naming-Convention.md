## What's In A Name?
Within my NagiosXI deployments I implement a naming convention consisting of four fields separated with double tacks.

`<os>--<class>--<category>--<descriptor>`

The handler parses the service name adding the extracted data to the $meta['serviceinfo'] array. This parse happens early within the handle_state_change() function making the key/pair values available for any custom judgement calls to be created.  

`
* $meta['seviceinfo'] = array();
* $meta['serviceinfo']['os'] = strtolower($os);
* $meta['serviceinfo']['class'] = strtolower($class);
* $meta['serviceinfo']['category'] = strtolower($category);
* $meta['serviceinfo']['desc'] = strtolower($desc);
`
 
**Service Names not following this naming convention will not return the desired effect**

