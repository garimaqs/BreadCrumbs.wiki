# New Method

Go to [engaging-ood.mit.edu](https://engaging-ood.mit.edu/pun/sys/dashboard/) to interactively access jupyter notebooks. 
***

# Old Method (still functional) 

## STEP 1. Submit the sbatch script for running jupyter notebooks

```
sbatch run-jn.sbatch
```

This will submit the file to run a job.  It may take some time for the job to run, depending on how busy the cluster is at the time.  Once the job begins to run you will see some information in the file called notebook_<JOBID>.out (JOBID will be the actual jobid of this job, eg notebook_478903.out.  

***

## STEP 2. View the out file
Run 

```
cat notebook_<JOBID>.out
``` 
to view the file onscreen. Upon doing this, you will see something as like:

  ```
The Jupyter Notebook is running at: http://10.1.4.34:47033/?token=SOME_RANDOM_HASH
```

The 2 important pieces of information here are the IP address, in this case 10.1.4.34 and the port number, 47033. You will need to use these to view the notebook from your local machine.  

***

## STEP 3: Tunnel a ssh session

To start working with the notebook you will need to tunnel a ssh session.  In your SSH tunnel you will use the Sloan login node (eosloan) to connect to the compute node (in the example above the compute node is at address 10.1.4.34) and transfer all the traffic back and forth between your computer and the compute node).  


Open a new session window from Terminal.app and type the following:

  ```
ssh -L <PORT_NUMBER>:<IP_ADDRESS>:<PORT_NUMBER> username@eosloan.mit.edu
```
For example:

  ```
ssh -L 47033:10.1.4.34:47033 garima@eosloan.mit.edu
```

***

## STEP 4: Run the jupyter notebook

Open a web browser on local machine and then use the URL from the job output file and paste it in your browsers location bar, for example my full URL was:

  `http://10.1.4.34:47033/?token=badef11b1371945b314e2e89b9a182f68e39dc40783ed68e`
Then replace the IP address with the word `localhost`.  For eg., the above URL should become
`http://localhost:47033/?token=badef11b1371945b314e2e89b9a182f68e39dc40783ed68e`. 
On hitting enter you should see your notebook running on an Engaging compute node.