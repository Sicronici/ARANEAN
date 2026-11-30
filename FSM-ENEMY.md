Finite State Machine

stateDiagram-v2
    [*] --> Idle : Start / Initialize

    Idle --> Move : state_timer < 0
    Move --> Idle : reached patrol destination

    Idle --> Recovery : Enter_Battle_Mode()
    Move --> Recovery : Enter_Battle_Mode()

    Recovery --> Ability : trigger_called && Can_Throw_Throwable()
    Recovery --> Attack : trigger_called && Player_In_Attack_Range()
    Recovery --> Chase : trigger_called && !Player_In_Attack_Range()

    Chase --> Attack : Player_In_Attack_Range()
    Attack --> Recovery : trigger_called && Player_In_Attack_Range()
    Attack --> Chase : trigger_called && !Player_In_Attack_Range()

    Ability --> Recovery : trigger_called

    Idle --> Dead : health_point <= 0
    Move --> Dead : health_point <= 0
    Recovery --> Dead : health_point <= 0
    Chase --> Dead : health_point <= 0
    Attack --> Dead : health_point <= 0
    Ability --> Dead : health_point <= 0

    Dead --> [*]
	
	
	
	stateDiagram-v2
    [*] --> Idle : Start / Initialize

    Idle --> Move : state_timer < 0
    Move --> Idle : reached patrol destination

    Idle --> RunToCover : Enter_Battle_Mode() && Can_Get_Cover()
    Idle --> Battle : Enter_Battle_Mode() && !Can_Get_Cover()
    Move --> RunToCover : Enter_Battle_Mode() && Can_Get_Cover()
    Move --> Battle : Enter_Battle_Mode() && !Can_Get_Cover()

    RunToCover --> Battle : reached cover

    Battle --> TossGrenade : Can_Throw_Grenade()
    Battle --> StormPlayer : Must_Storm_Player()
    Battle --> RunToCover : Phantom + Ready_To_Change_Cover() && Ready_To_Leave_Cover()

    TossGrenade --> Battle : trigger_called

    StormPlayer --> Battle : close enough + seeing player (or timer for Unstoppable)

    Idle --> Dead : health_point < 0
    Move --> Dead : health_point < 0
    Battle --> Dead : health_point < 0
    RunToCover --> Dead : health_point < 0
    StormPlayer --> Dead : health_point < 0
    TossGrenade --> Dead : health_point < 0

    Dead --> [*]