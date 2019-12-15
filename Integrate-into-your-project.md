Currently, PyTouchBar is compatible only with Tkinter and Pygame.
To make your window "hosting" a TouchBar, you'll need to prepare the window with the following command, depending on the graphic module you are using:

### Tkinter
If you are using Tkinter, you'll need to use this command:

    ptb.prepare_tk_windows(window1, window2, ...)
    
For example, a typical example would be:

    root = Tk()
    ptb.prepare_tk_windows(root)
    lbl = Label(root, text="Button")
    lbl.pack()
    root.mainloop()

### Pygame
If you are using PyGame, you'll need to use this command just after setting the window parameters:

     ptb.prepare_pygame()
   
For example, a typical example would be:

    pygame.init()
    surface = pygame.display.set_mode((100,200))
    ptb.prepare_pygame()
    pygame.display.set_caption('Title')
    
    while True:
	  	for event in pygame.event.get():
			  if event.type == pygame.QUIT:
				  pygame.quit()
				  break