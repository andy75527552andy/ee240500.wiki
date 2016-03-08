# Lab4 Preview Report 
### Topics
* Network file systems
* /etc/exports

### Network file systems
* **Introduction**  
Network file systems(NSF)，網路檔案系統，是使不同系統的電腦之間，分享個別檔案服務的伺服器，由美國SUN公司所開發。NFS伺服器使電腦將網路上的遠端目錄掛載在本地端的電腦上，使在自己的電腦上使用遠端的檔案夾的內容，使遠端的目錄看起來跟在自己電腦中的磁碟分割槽(partition)一樣。 
* **Related parts of our lab**  
NSF是我們這一次主要修改的對象。我們要將它下載並安裝進我們主機並在kernel裡面recompile，在重新用kermit在板子上面安裝一次，使我們的板子能夠分享主機的目錄（/mnt/rfs），也就是將主機的（/mnt/rfs）掛載到板子上的（/mnt/arm_root）。之後在1-4步驟甚至可以使用NFS在我們的host上面就可以boot我們的板子。步驟1-5則是在host上使用 gstreamer（一個基於流水線的多媒體框架）來控制攝影鏡頭。
* **Questions about the topic or our lab**
也就是將主機的（/mnt/rfs）掛載到板子上的（/mnt/arm_root）嗎還是板子的root阿？

/mnt/rfs 跟$PRJROOT/rootfs的關係是什麼？

nfs-utils-client是要幹嘛的？

1-2要下載的rpm package是要幹嘛的？

permission bits 755是什麼，為什麼是755?

1-4的bootcmd是什麼？

1-4的Reload要幹嘛？

helloworld_arm跟helloworld.c是差在哪裡呢？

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