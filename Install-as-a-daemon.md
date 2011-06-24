

    ###Use the headphonesinit.d file:  
  
    adjust settings in file (installpath and run as user)  
    sudo cp headphonesinit.d /etc/init.d/headphones
    sudo chmod +x /etc/init.d/headphones  
    sudo update-rc.d /etc/init.d/headphones defaults  
    sudo /etc/init.d/headphones start | stop | reload | restart