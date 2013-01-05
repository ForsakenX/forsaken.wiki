# Some Code Paths

```c
RenderScene()
{
	switch( MyGameStatus )
	{
	case STATUS_ChangeLevelPostInitView:
		/* read in a pic file */
		LoadPickupsPositions()
		{
			if( ! SinglePlayer && RandomPickups && ( NumRegenPoints > 1 ) )
				RandomizePickups()
				{
					/* swaps around regen points */
				}
		}
		break;
	}
	MainRoutines()
	{
		/* reads global regeneration queque
		   and create the pickups needed */
		RegeneratePickups()
		{
			/* creates a pickup and tells everyone about it */
			RegeneratePickup()
			{
				/* create a pickup in our game */
				InitOnePickup()
				{
				}
				/* tell other players in online game
				   that where this pickup is located */
				DropPickupSend()
				{
				}
			}
		}
	}
}


/* Global Regeneration Queque's */
AddPickupToRegen()
{
	/* regen queque's */
	NumPrimWeapons[
		TROJAX
		PYROLITE_RIFLE
		TRANSPULSE_CANNON
		SUSS_GUN
		LASER
	]
	SecAmmoUsed[
		MUGMISSILE
		SOLARISMISSILE
		MULTIPLEMISSILE
		THIEFMISSILE
		SCATTERMISSILE
		TITANSTARMISSILE
		GRAVGONMISSILE
		SPIDERMINE
		QUANTUMMINE
		PINEMINE
		PURGEMINE
	]
	NumPowerPods
	NumSuperNashrams
	NumStealths
	NumInvuls
	NumOrbs
}
```