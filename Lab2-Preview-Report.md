# Lab1 Preview Report 
### Topics
* Introduce to "booting and boot loader"
* Introduce to "kermit"
* Introduce to "tar"
* Introduce to "root"
* Introduce to "tar"

但是第一種方法是使用主機下載內核與“ramdisk rootfs with tftp（Trivial File Transfer Protocol）”，並開啓成一個內核與DRAM的分割中的RAMF。
The goal of the lab is to boot embedded Linux for Nitrogen6X (Freescale imx.6 SoC) with prebuilt kernel and rootfs. We will demonstrate two different booting procedures. Both will first boot into U-boot (bootloader). 
The first method will download kernel and ramdisk rootfs with tftp from the host and boot into the kernel with a ramfs partition residing in DRAM. 
The second method retrieve a kernel from micro SD card and boot with a filesystem also in micro SD (ext3 partition).


### Introduce to "booting and boot loader"
* **Introduction**
booting 是指“啓動電腦”的動作。
boot loader則是啟動作業系統的程式。在BIOS開機完成後，bootloader就接著初始化硬體裝置、建立記憶體空間的對映，以便為作業系統內核準備好正確的軟硬體環境。

* **Related parts of our lab**  
我們前一堂課已經在外接硬碟上安裝好一套Linux的作業系統--Ubuntun。這週lab2主題為Booting an embedded Linux system，意思是要我們啓動一個嵌入式的Linux系統。而本週則是在這個系統下要我們使用到預建的kernel(內核）和root file system（根文件系統）啓動(boot)Nitrogen6X（嵌入式系統的主機板?)。
無論用哪種方法，都會首先使用到的boot loader，這次我們採用的是U-boot。但是第一種方法是使用主機下載內核與ramdisk的使用tftp（Trivial File Transfer Protocol）的根文件系統，並開啓成一個內核與DRAM（Dynamic Random Access Memory)的分割中的RAMF。第二種是從micro SD卡存取內核，並同樣在micro SD卡啓動一個檔案系統。
* **Question to the lab**
嵌入式系統這門課所接觸的領域是我先前完全陌生的。這次的tutorial中有許多名詞我就算經過查資料後也不十分清楚實際的意義與運行原理。不過有一些經過查資料後發現其實且平時就熟悉windows作業系統的我們也有接觸過。
以下是我對一些名詞的理解，但都不是非常確定像是我第一接觸root file system（根文件系統）這個名詞。後來發現根文件系統是包括在一個硬碟分區的目錄結構，就像平常熟悉的C槽與D槽。而我們要啓動一個作業系統，必定要建立起硬碟的目錄。此外，第一種方法中的ramdisk則是利用RAM模擬作為硬體使用。

為什麼要在板子的快閃記憶體上安裝U-boot呢？
imx_usb_loader的目的是什麼啊？tutorial的這段是答案嗎？“Download imx_usb_loader.tar.bz2 and move it to ~/lab2 (Files are downloaded to ~/Downloads by default). This library allows us to send commands from hosts to the boards, Nitrogen6X.”
下面的檔案我不懂作用為何？
u-boot.nitrogen6q and 6x_upgrade
FAT partition？
gparted？


### Introduce to "kermit"

kermit是一種檔案傳輸的協定，它是一種通訊軟體。可以作為提供終端機模擬與檔案傳輸兩種功能。該協議於1989年由美國哥倫比亞大學開發，由於在Kermit the Frog之後而獲得此名。
* **Related parts of our lab**  
kermit作為終端機使用時，會先在首頁（home directory）初始化檔案––.kermrc中執行指令後，才會執行其他的指令。因此可以很方便的將我們要執行的指令先放在初始化檔案中。如此一來，之後要執行的指令都會先執行初始化檔案中的指令後，才會再執行。除了視為統一我們的指令格式，也不用每次都要再打一遍重複的指令。

### Introduce to "tar"

tar是Unix和類Unix系統上的壓縮工具，他可以將多個文件合併為一個文件（壓縮檔），打包後的文件名為"tar"。
* **Related parts of our lab**  
我們這次下載U-boot壓縮檔使用的就是tar，

### Introduce to "root"

root是在Unix與類Unix系統中，開啓或是停止各項服務，以及操作全系統檔案（system-wide）時需要的是administrator account（管理者帳戶？），這種帳戶稱作為root，也就是對所有檔案與程式擁有所有權限的使用者。在類Unix系統啟動過程中啟動的第一個程式（常被稱為init）就是以root權限執行。
* **Related parts of our lab** 
安裝tftpd需要動到的root的權限。
* **Question to the lab**
administrator和user的關係並不是很懂，平常也不太常碰到administrator這塊。還是有點不太懂。
安裝tftpd跟之前做的步驟有哪裡不同，導致安裝tftpd需要動到root的權限？
為什麼要Set U-Boot environment for internet access？


