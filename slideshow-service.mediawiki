Running a slideshow is done with the help of a system service.
The images to show are listed in the file <code>home/canvas/Pictures/imageList.txt</code>.
It suffices to modify the image list file to restart the slideshow.

= Slideshow service =

The slideshow service is defined by a service definition file.
Some variables, such as the 

== Environment variables ==

Edit the configuration file:
 nano /home/canvas/Pictures/canvas.conf
and write:
 CANVAS_SLIDE_INTERVAL=10
 CANVAS_IMAGE_LIST=/home/canvas/Pictures/imageList.txt

If you want to have these environment variables in the console, edit the aliases definition file:
 nano ~/.bash_aliases
and add:
 CANVAS_VARIABLES_FILE=/home/canvas/Pictures/canvas.conf
 if [ -r $CANVAS_VARIABLES_FILE ]; then
   set -a
   . $CANVAS_VARIABLES_FILE
   set +a
 fi

To immediately load the aliases definitions, type:
 source ~/.bash_aliases

== Service definition ==

Edit the system description for the slideshow service:
 sudo nano /etc/systemd/system/canvas.service

And paste:
 [Unit]
 Description=Picture frame slideshow (fbi)
 After=systemd-user-sessions.service local-fs.target
 Conflicts=getty@tty1.service
 After=getty@tty1.service
 
 [Service]
 Type=simple
 User=canvas
 Group=users
 SupplementaryGroups=video tty input
 EnvironmentFile=/home/canvas/Pictures/canvas.conf
 PAMName=login
 StandardInput=tty
 StandardOutput=journal
 StandardError=journal
 TTYPath=/dev/tty1
 TTYReset=yes
 TTYVHangup=yes
 TTYVTDisallocate=yes
 ExecStart=/usr/bin/fbi -T 1 -noverbose -a -t ${CANVAS_SLIDE_INTERVAL} -l ${CANVAS_IMAGE_LIST}
 Restart=on-failure
 RestartSec=5
 
 [Install]
 WantedBy=multi-user.target


Start the service:
 sudo systemctl daemon-reload
 sudo systemctl start canvas.service
 
 sudo systemctl enable canvas.service

== Changing the image file list ==

The service can be automatically restarted when the image file list changes.

For this, edit a watcher service on this file:
 sudo nano /etc/systemd/system/canvas-watch.path
and paste:
 [Unit]
 Description=Watch the canvas slideshow image list
 
 [Path]
 PathChanged=/home/canvas/Pictures/imageList.txt
 Unit=canvas-restart.service
 
 [Install]
 WantedBy=multi-user.target

Next, edit the restart service configuration file:
 sudo nano /etc/systemd/system/canvas-restart.service
and paste:
 [Unit]
 Description=Restart the canvas slideshow after the image list changed
 
 [Service]
 Type=oneshot
 ExecStart=/usr/bin/systemctl restart canvas.service

Activate the restart service
 sudo systemctl daemon-reload
 sudo systemctl enable --now canvas-watch.path

List a files directory:
 NEW_LIST='Tintoretto'
 CANVAS_PICTURES_DIR='/home/canvas/Pictures/'
 ls -l $CANVAS_PICTURES_DIR/$NEW_LIST/

Create an new image file list:
 NEW_LIST='Tintoretto'
 CANVAS_PICTURES_DIR='/home/canvas/Pictures/'
 find $CANVAS_PICTURES_DIR/$NEW_LIST/ -type f > $CANVAS_PICTURES_DIR/imageList.txt

If image and other files are mixed, it is possible to filter them by kind:
 find $CANVAS_PICTURES_DIR/$NEW_LIST/ -exec file --mime-type {} \+ | awk -F: '{if ($2 ~/image\//) print $1}' > $CANVAS_PICTURES_DIR/imageList.txt
 cat $CANVAS_PICTURES_DIR/imageList.txt
