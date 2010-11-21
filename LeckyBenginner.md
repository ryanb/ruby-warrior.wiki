```ruby

class Player
  def play_turn(warrior)
	@action = false
	@backward ||= false
		
	# shoot_backward!
  	if warrior.look(:backward)[2].enemy? and !@action
  		warrior.shoot!(:backward)
  		@action = true
  	end
  	
  	# walk_backward!
  	if warrior.look(:backward)[1].captive? and !@action
  		warrior.walk!(:backward)
  		@action = true
  	end
  	
  	# rescue_backward!
  	if warrior.look(:backward)[0].captive? and !@action
  		warrior.rescue!(:backward)
  		@action = true
  	end
  	
	# pivot!
	if !@action
		for space in warrior.look
			break if space.stairs? or space.captive?
			@backward = true if space.wall?
		end
	end
  	
  	# rescue!
  	if warrior.feel.captive? and !@action
  		warrior.rescue! 
  		@action = true
  	end
  	
  	# shoot!
  	if !@action
  		if !@backward
				for space in warrior.look
					break if space.captive?
					if space.enemy? and !@action
						warrior.shoot!
						@action = true
					end
				end
			else
				for space in warrior.look(:backward)
					break if space.captive?
					if space.enemy? and !@action
						warrior.shoot!(:backward)
						@action = true
					end
				end
			end
		end
  	
  	# walk!
	warrior.walk!(:backward) if !@action and @backward
	warrior.walk! if !@action and !@backward
  end  
end# End Class Player
```