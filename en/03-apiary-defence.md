The figure shows the main elements of a state machine diagram, which we will look at in
more detail in the next modules of the course. To change the program of the "Stapler" so
that it retreats from the enemy, it is enough to select the "`Attack`" state and add a new
command there, "`Navigation.MoveFromTarget()`" (*Навигация.ДвигатьсяОтЦели()*), that runs on
entering the state ("`General`" (*Общие*) → "`Entry`" (*Вход*) → "`Navigation`" →
"`MoveFromTarget`"). After saving the program, you can try it out on one or several
"Staplers". And after that, return to the discussion between the Tactician and the
Programmer about what else needs to be improved in the drones' work.
