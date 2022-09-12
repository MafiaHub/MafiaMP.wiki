# Vehicles

**Show/Hide Vehicle**
~~~~
game.game:GetActivePlayer():GetOwner():Show()
game.game:GetActivePlayer():GetOwner():Hide()
~~~~

**Position**
~~~~
game.game:GetActivePlayer():GetOwner():Rotate(x) x - Math:newVector()
~~~~

**Damage**
~~~~
game.game:GetActivePlayer():GetOwner():GetDamage()
~~~~

**Fuel**
~~~~
game.game:GetActivePlayer():GetOwner():GetActualFuel()
game.game:GetActivePlayer():GetOwner():SetActualFuel(x)          x - int(0-100)
game.game:GetActivePlayer():GetOwner():FadeFuelEffectStart(x, y) x, y - int(0-100)
game.game:GetActivePlayer():GetOwner():FadeFuelEffectStop()
game.game:GetActivePlayer():GetOwner():GetFuelTankCapacity()
~~~~

**Engine**
~~~~
game.game:GetActivePlayer():GetOwner():SetEngineOn(x, y)    x, y - bool
game.game:GetActivePlayer():GetOwner():IsEngineOn()
game.game:GetActivePlayer():GetOwner():GetEngineRotations()
~~~~

**Motor**
~~~~
game.game:GetActivePlayer():GetOwner():GetMotorDamage()
game.game:GetActivePlayer():GetOwner():SetMotorDamage(x)      x - int(0-100)
game.game:GetActivePlayer():GetOwner():SetMotorBadTune(x)     x - bool
game.game:GetActivePlayer():GetOwner():SetMotorMalfunction(x) x - bool
~~~~
**Wheels**
~~~~
game.game:GetActivePlayer():GetOwner():GetWheelPos(x)           x - int(1-4)
game.game:GetActivePlayer():GetOwner():GetWheel(x)              x - int(1 - Front, 2 - Rear)
game.game:GetActivePlayer():GetOwner():SetWheel(x, y)           x - int(1 - Front, 2 - Rear), y - str(NameOfWheels)
game.game:GetActivePlayer():GetOwner():IsWheelsProtected()
game.game:GetActivePlayer():GetOwner():SetWheelsProtected()     x - bool
game.game:GetActivePlayer():GetOwner():SetWheelsProtected(x, y) x - int(colorID)(Rear), y - int(colorID)(Tire)
game.game:GetActivePlayer():GetOwner():UTTCarWheelChange(x)     x - int
~~~~

# Player
~~~~
game.game:GetActivePlayer():AnimPlay(x, y)                      x - str(The name of the animation like: "SC_Sitting_Chair_Hold"),  y - bool
game.game:GetActivePlayer():SetControlStyle(x)                 x - enums.ControlStyle? (? - .FREE, .LOCKED, .CAR, .FRIENDLY, .HARBOR, .PRISON)
game.game:GetActivePlayer():SwitchDefaultPlayerSpawnProfile(x) x - hash (The hash of the model that you want to change to)
~~~~

# Director
~~~~
game.director:CityTransfer(x, y) x - int(The Mission(City) ID (This value has been set in ingame.sds in xbin Files))  y - str(The name of the city 
                                 (lostheaven, steamboat, menu and scotch are available) Example: game.director:CityTransfer("Lost Heaven", "lostheaven")
~~~~

# SDS
~~~~
game.game:LoadSds(x) x - str(The Path of the SDS file like: "/sds/$FOLDER_NAME/$SDS_NAME")
~~~~