# iBrowser VirtualBox Appliance

## Verify Version

<span class="thick">Compiled with Virtualbox 4.3.24</span> 
<span class="thick">Also install VirtualBox Extension Pack from [HERE](https://www.virtualbox.org/wiki/Downloads)</span>

## Import

### Import file

![](https://raw.githubusercontent.com/sauloal/introgressionbrowser/gh-pages/virtualization/vbox/01_import.png)

### Select file

![](https://raw.githubusercontent.com/sauloal/introgressionbrowser/gh-pages/virtualization/vbox/02_select.png)

### Configure

#### General

![](https://raw.githubusercontent.com/sauloal/introgressionbrowser/gh-pages/virtualization/vbox/03_setup_general.png)
Keep standard values

#### System

![](https://raw.githubusercontent.com/sauloal/introgressionbrowser/gh-pages/virtualization/vbox/04_system.png)
<span class="thick">Set the memory according to your own machine specs</span>

#### Display

![](https://raw.githubusercontent.com/sauloal/introgressionbrowser/gh-pages/virtualization/vbox/05_display.png)
Keep standard values

#### Storage

![](https://raw.githubusercontent.com/sauloal/introgressionbrowser/gh-pages/virtualization/vbox/06_storage.png)
<span class="thick">Verify that there's no CDROM attached</span>

#### Network

![](https://raw.githubusercontent.com/sauloal/introgressionbrowser/gh-pages/virtualization/vbox/07_network.png)
<span class="thick">Click in "Port Forward"</span>

### Port Forward

![](https://raw.githubusercontent.com/sauloal/introgressionbrowser/gh-pages/virtualization/vbox/08_network_port_forward.png)
<span class="thick">Verify that port 10000 is being forwarded</span>

#### Shared Folder

### Download Sample data

The data used in the iBrowser paper can be downloaded using [BitTorrent Sync](http://www.getsync.com/download) using the following read-only key: **[key](https://link.getsync.com/#f=ibrowser_data&sz=46E9&s=O6566OWYA7PXFTFOPTP6YJSQMWAECO3A&i=C3HUG5U7E3WT6KWJFAA6GK25Z53HC3AYT&p=CC75HO3ZKY5UJAT5JR6ILHQLKI3XPEJZ)**.

![](https://raw.githubusercontent.com/sauloal/introgressionbrowser/gh-pages/virtualization/vbox/09_01_btsync_add.png)![](https://raw.githubusercontent.com/sauloal/introgressionbrowser/gh-pages/virtualization/vbox/09_02_btsync_key.png)![](https://raw.githubusercontent.com/sauloal/introgressionbrowser/gh-pages/virtualization/vbox/09_03_btsync_path.png)
<span class="thick">Select a path where the data will reside. e.g: d:\ibrowser_data\</span>

### Point the data to VBox

![](https://raw.githubusercontent.com/sauloal/introgressionbrowser/gh-pages/virtualization/vbox/09_04_shared_folders.png)
<span class="thick">Share the folder where the data will reside under the name "DATA". e.g: d:\ibrowser_data\</span>

## Run Machine

### Run

![](https://raw.githubusercontent.com/sauloal/introgressionbrowser/gh-pages/virtualization/vbox/10_run.png)

### Visualization

<span class="thick">It is not necessary to login in order to <u>visualize</u> data.</span> iBrowser will run automatically uppon boot.

#### Browser

![](https://raw.githubusercontent.com/sauloal/introgressionbrowser/gh-pages/virtualization/vbox/12_browser.png)
<span class="thick">Wait 30 seconds after boot. Open your browser (firefox or chrome)</span> and point it to <span class="thick">[http://127.0.0.1:10000](http://127.0.0.1:10000)</span>

### Analysis

![](https://raw.githubusercontent.com/sauloal/introgressionbrowser/gh-pages/virtualization/vbox/11_login.png)
Login credentials are **Username:** ibrowser **Pass:** ibrowser 
<span class="thick">If you find only a black screen, press Ctrl+Alt+F1</span>
