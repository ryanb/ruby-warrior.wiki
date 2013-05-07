class Player		
    def play_turn(warrior)   
    	@nothing ||= 0
    	@back |= 0
    	if @back != 1
		view_Enemy(warrior,:backward,1) 
	else
		@back = 0
		walk(warrior,:backward)
	end
    end	
    def view_Enemy(warrior,to,dir)	  
	if dir <= 2
  	    dir+=1
	    if warrior.feel(to).enemy?
	        attack(warrior,to)
	    else	      		
	    	view_Enemy(warrior,:forward,dir)
	    end 	  
	else
	    view_Archers(warrior,:backward,1)  	
	end
    end 	
    def view_Archers(warrior,to,dir)
        if dir <= 2
	    dir+=1
	    if warrior.look(to)[1].to_s == "Thick Sludge"  || warrior.look(to)[2].to_s == "Thick Sludge"      || warrior.look(to)[1].to_s == "Archer"  || warrior.look(to)[2].to_s == "Archer" || warrior.look(to)[1].to_s == "Wizard"  || warrior.look(to)[2].to_s == "Wizard" ||	warrior.look(to)[1].to_s == "Sludge"  || warrior.look(to)[2].to_s == "Sludge"    	  			
	    if warrior.feel(to).captive?
	    	@back = 1
	    	warrior.rescue!to
	    else
    		if warrior.look(to)[1].to_s == "Captive"	    		
  		    walk(warrior,to)
	    	else	
	      	    shoot(warrior,to)
	  	end
	     end	
	    else
	      view_Archers(warrior,:forward,dir)
	    end
	   else
	      if warrior.health < 10
	      reload_Health(warrior)
	    	else
	      view_Rescue(warrior,:backward,1)
	      end 
	  end	  
	end		
	def reload_Health(warrior)
	  if warrior.health<20
	  	@nothin = 0;
	    warrior.rest!	    
	  else
	        view_Rescue(warrior,:backward,1)
	  end  
	end	  	
	def view_Rescue(warrior,to,dir)

	  if dir <= 2
			dir+=1
	    if warrior.feel(to).captive?
	    	@nothin = 0;
	        warrior.rescue!to
	      
	    else 
	      
	      view_Rescue(warrior,:forward,dir)
	    end
	else
		view_Wall(warrior,:forward,1)
	  end	  
	end	  
	#ver muro
	def view_Wall(warrior,to,dir)	  
	  	if !warrior.feel(:forward).wall? && @nothing <=8
	  		@nothing+=1
	  		walk(warrior,:forward)

	    else 	      		
	    	if !warrior.feel(:backward).wall? 
	      		walk(warrior,:backward)
	      	else
	      	    walk(warrior,:backward)	
	      	end
	    end			     
	end		
	def walk(warrior,to)
	  warrior.walk!to
	end		
	def attack(warrior,to)
		@nothin = 0
	  warrior.attack!to
	end		
	def shoot(warrior,to)
		@nothin = 0
	  warrior.shoot!to
	end
	
end
