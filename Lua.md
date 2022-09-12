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