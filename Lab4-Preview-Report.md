# Lab4 Preview Report 
### Topics
* Network file systems
* /etc/exports

### Network file systems
* **Introduction**  
Network file systems(NSF)，網路檔案系統，是使不同系統的電腦之間，分享個別檔案服務的伺服器，由美國SUN公司所開發。NFS伺服器使電腦將網路上的遠端目錄掛載在本地端的電腦上，使在自己的電腦上使用遠端的檔案夾的內容，使遠端的目錄看起來跟在自己電腦中的磁碟分割槽一樣。(partition) 
* **Related parts of our lab**  
NSF是我們這一次主要修改的對象。我們要將它下載並安裝進我們的kernel裡面，在重新在kermit上面comopile一次。
* **Questions about the topic or our lab**
1-2要下載的package是要幹嘛的？

### /etc/exports
* **Introduction**  
為NFS 的主要設定檔，在這邊要包含Dir_To_Export Client_IPs
Dir_To_Export也就是我們要跟host分享的目錄
Client_IPs為指定可以存取分享目錄的IP
* **Related parts of our lab**  
 contents  
* **Questions about the topic or our lab**
192.168.1.0/24, the /24 means that only the first 24 bits of this address are matched. 這串IP的前24是什麼意思，還有跟192.168.1.0/255.255.255.0.為什麼是一樣的東西？
Client_IPs為指定可以存取分享目錄的IP（要怎麼指定？）

Router IP:192.168.1.1（固定）
Host IP  :192.168.1.2（自行設定）
Board IP :192.168.1.(?)（不一定）