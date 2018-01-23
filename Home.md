Welcome to the thorlabs_python_low-level wiki!

Example of move 👍 

`abs_dist = 10 # mm`

`command_moveAbs1 = thorlabs_lowlvl_list.commandGen_moveAbsXY_meth(1, abs_dist)`

`motor_stageXY.write(command_moveAbs1) # move dist`