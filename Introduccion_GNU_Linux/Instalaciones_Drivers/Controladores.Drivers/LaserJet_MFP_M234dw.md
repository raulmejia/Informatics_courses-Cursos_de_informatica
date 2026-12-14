sudo apt get update
sudo apt install hplip hplip-gui


After installation, run "$ hp-setup" to configure the printer.

For your MFP model, after configuring the printer, you usually need to run "$ sudo hp-plugin -i" to install HP's proprietary plugin to enable the scanning function.



Suscess:
After installing Cups, with the usb cabel=   
hp-setup    
lpadmin -d HP_LaserJet_MFP_M232-M237   
lp -d HP_LaserJet_MFP_M232-M237 /usr/share/cups/data/testprint    
