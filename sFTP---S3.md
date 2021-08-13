From the assignment: 
> They are ustilizing [...] an FTP server for document storage. [...] All the above services are hosted on several virtual machines.

The client was using a FTP server for document storage, we decided to use DocumentDB for this purpose as well. 
We'll connect the DocumentDB through sFTP for object migration and the client will also be able to connect through this way to upload documents to the cluster.