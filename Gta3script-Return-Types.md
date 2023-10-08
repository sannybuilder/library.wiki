| Opcode | Name | Return Type (SBL) | Return Type (Game)
| --- | --- | --- | --- |
0004 | SET_VAR_INT | int | int
0005 | SET_VAR_FLOAT | float | float
0006 | SET_LVAR_INT | int | int
0007 | SET_LVAR_FLOAT | float | float
0008 | ADD_VAL_TO_INT_VAR | int | int
0009 | ADD_VAL_TO_FLOAT_VAR | float | float
000A | ADD_VAL_TO_INT_LVAR | int | int
000B | ADD_VAL_TO_FLOAT_LVAR | float | float
000C | SUB_VAL_FROM_INT_VAR | int | int
000D | SUB_VAL_FROM_FLOAT_VAR | float | float
000E | SUB_VAL_FROM_INT_LVAR | int | int
000F | SUB_VAL_FROM_FLOAT_LVAR | float | float
0010 | MULT_INT_VAR_BY_VAL | int | int
0011 | MULT_FLOAT_VAR_BY_VAL | float | float
0012 | MULT_INT_LVAR_BY_VAL | int | int
0013 | MULT_FLOAT_LVAR_BY_VAL | float | float
0014 | DIV_INT_VAR_BY_VAL | int | int
0015 | DIV_FLOAT_VAR_BY_VAL | float | float
0016 | DIV_INT_LVAR_BY_VAL | int | int
0017 | DIV_FLOAT_LVAR_BY_VAL | float | float
0053 | CREATE_PLAYER | Player | int
0058 | ADD_INT_VAR_TO_INT_VAR | int | int
0059 | ADD_FLOAT_VAR_TO_FLOAT_VAR | float | float
005A | ADD_INT_LVAR_TO_INT_LVAR | int | int
005B | ADD_FLOAT_LVAR_TO_FLOAT_LVAR | float | float
005C | ADD_INT_VAR_TO_INT_LVAR | int | int
005D | ADD_FLOAT_VAR_TO_FLOAT_LVAR | float | float
005E | ADD_INT_LVAR_TO_INT_VAR | int | int
005F | ADD_FLOAT_LVAR_TO_FLOAT_VAR | float | float
0060 | SUB_INT_VAR_FROM_INT_VAR | int | int
0061 | SUB_FLOAT_VAR_FROM_FLOAT_VAR | float | float
0062 | SUB_INT_LVAR_FROM_INT_LVAR | int | int
0063 | SUB_FLOAT_LVAR_FROM_FLOAT_LVAR | float | float
0064 | SUB_INT_VAR_FROM_INT_LVAR | int | int
0065 | SUB_FLOAT_VAR_FROM_FLOAT_LVAR | float | float
0066 | SUB_INT_LVAR_FROM_INT_VAR | int | int
0067 | SUB_FLOAT_LVAR_FROM_FLOAT_VAR | float | float
0068 | MULT_INT_VAR_BY_INT_VAR | int | int
0069 | MULT_FLOAT_VAR_BY_FLOAT_VAR | float | float
006A | MULT_INT_LVAR_BY_INT_LVAR | int | int
006B | MULT_FLOAT_LVAR_BY_FLOAT_LVAR | float | float
006C | MULT_INT_VAR_BY_INT_LVAR | int | int
006D | MULT_FLOAT_VAR_BY_FLOAT_LVAR | float | float
006E | MULT_INT_LVAR_BY_INT_VAR | int | int
006F | MULT_FLOAT_LVAR_BY_FLOAT_VAR | float | float
0070 | DIV_INT_VAR_BY_INT_VAR | int | int
0071 | DIV_FLOAT_VAR_BY_FLOAT_VAR | float | float
0072 | DIV_INT_LVAR_BY_INT_LVAR | int | int
0073 | DIV_FLOAT_LVAR_BY_FLOAT_LVAR | float | float
0074 | DIV_INT_VAR_BY_INT_LVAR | int | int
0075 | DIV_FLOAT_VAR_BY_FLOAT_LVAR | float | float
0076 | DIV_INT_LVAR_BY_INT_VAR | int | int
0077 | DIV_FLOAT_LVAR_BY_FLOAT_VAR | float | float
0078 | ADD_TIMED_VAL_TO_FLOAT_VAR | float | float
0079 | ADD_TIMED_VAL_TO_FLOAT_LVAR | float | float
007A | ADD_TIMED_FLOAT_VAR_TO_FLOAT_VAR | float | float
007B | ADD_TIMED_FLOAT_LVAR_TO_FLOAT_LVAR | float | float
007C | ADD_TIMED_FLOAT_VAR_TO_FLOAT_LVAR | float | float
007D | ADD_TIMED_FLOAT_LVAR_TO_FLOAT_VAR | float | float
007E | SUB_TIMED_VAL_FROM_FLOAT_VAR | float | float
007F | SUB_TIMED_VAL_FROM_FLOAT_LVAR | float | float
0080 | SUB_TIMED_FLOAT_VAR_FROM_FLOAT_VAR | float | float
0081 | SUB_TIMED_FLOAT_LVAR_FROM_FLOAT_LVAR | float | float
0082 | SUB_TIMED_FLOAT_VAR_FROM_FLOAT_LVAR | float | float
0083 | SUB_TIMED_FLOAT_LVAR_FROM_FLOAT_VAR | float | float
0084 | SET_VAR_INT_TO_VAR_INT | int | int
0085 | SET_LVAR_INT_TO_LVAR_INT | int | int
0086 | SET_VAR_FLOAT_TO_VAR_FLOAT | float | float
0087 | SET_LVAR_FLOAT_TO_LVAR_FLOAT | float | float
0088 | SET_VAR_FLOAT_TO_LVAR_FLOAT | float | float
0089 | SET_LVAR_FLOAT_TO_VAR_FLOAT | float | float
008A | SET_VAR_INT_TO_LVAR_INT | int | int
008B | SET_LVAR_INT_TO_VAR_INT | int | int
008C | CSET_VAR_INT_TO_VAR_FLOAT | int | int
008D | CSET_VAR_FLOAT_TO_VAR_INT | float | float
008E | CSET_LVAR_INT_TO_VAR_FLOAT | int | int
008F | CSET_LVAR_FLOAT_TO_VAR_INT | float | float
0090 | CSET_VAR_INT_TO_LVAR_FLOAT | int | int
0091 | CSET_VAR_FLOAT_TO_LVAR_INT | float | float
0092 | CSET_LVAR_INT_TO_LVAR_FLOAT | int | int
0093 | CSET_LVAR_FLOAT_TO_LVAR_INT | float | float
0094 | ABS_VAR_INT | int | int
0095 | ABS_LVAR_INT | int | int
0096 | ABS_VAR_FLOAT | float | float
0097 | ABS_LVAR_FLOAT | float | float
0098 | GENERATE_RANDOM_FLOAT | float | float
0099 | GENERATE_RANDOM_INT | int | int
009A | CREATE_CHAR | Char | int
00A0 | GET_CHAR_COORDINATES | float, float, float | float, float, float
00A5 | CREATE_CAR | Car | int
00AA | GET_CAR_COORDINATES | float, float, float | float, float, float
00BF | GET_TIME_OF_DAY | int, int | int, int
00C1 | GET_MINUTES_TO_TIME_OF_DAY | int | int
00D9 | STORE_CAR_CHAR_IS_IN | Car | int
00E2 | GET_PAD_STATE | int | int
0107 | CREATE_OBJECT | Object | int
010B | STORE_SCORE | int | int
0129 | CREATE_CHAR_INSIDE_CAR | Char | int
014B | CREATE_CAR_GENERATOR | CarGenerator | int
0161 | ADD_BLIP_FOR_CAR_OLD | Blip | int
0167 | ADD_BLIP_FOR_COORD_OLD | Blip | int
0172 | GET_CHAR_HEADING | float | float
0174 | GET_CAR_HEADING | float | float
0176 | GET_OBJECT_HEADING | float | float
0186 | ADD_BLIP_FOR_CAR | Blip | int
0187 | ADD_BLIP_FOR_CHAR | Blip | int
0188 | ADD_BLIP_FOR_OBJECT | Blip | int
018A | ADD_BLIP_FOR_COORD | Blip | int
01BB | GET_OBJECT_COORDINATES | float, float, float | float, float, float
01BD | GET_GAME_TIMER | int | int
01C0 | STORE_WANTED_LEVEL | int | int
01C8 | CREATE_CHAR_AS_PASSENGER | Char | int
01E9 | GET_NUMBER_OF_PASSENGERS | int | int
01EA | GET_MAXIMUM_NUMBER_OF_PASSENGERS | int | int
01F5 | GET_PLAYER_CHAR | Char | int
01FA | READ_KILL_FRENZY_STATUS | int | int
01FB | SQRT | float | float
0208 | GENERATE_RANDOM_FLOAT_IN_RANGE | float | float
0209 | GENERATE_RANDOM_INT_IN_RANGE | int | int
0213 | CREATE_PICKUP | Pickup | int
0226 | GET_CHAR_HEALTH | int | int
0227 | GET_CAR_HEALTH | int | int
0293 | GET_CONTROLLER_MODE | ControllerMode | int
0298 | GET_NUM_OF_MODELS_KILLED_BY_PLAYER | int | int
029B | CREATE_OBJECT_NO_OFFSET | Object | int
02A7 | ADD_SPRITE_BLIP_FOR_CONTACT_POINT | Blip | int
02A8 | ADD_SPRITE_BLIP_FOR_COORD | Blip | int
02C0 | GET_CLOSEST_CHAR_NODE | float, float, float | float, float, float
02C1 | GET_CLOSEST_CAR_NODE | float, float, float | float, float, float
02CE | GET_GROUND_Z_FOR_3D_COORD | float | float
02CF | START_SCRIPT_FIRE | ScriptFire | int
02DD | GET_RANDOM_CHAR_IN_ZONE | Char | int
02E1 | CREATE_MONEY_PICKUP | Pickup | int
02E3 | GET_CAR_SPEED | float | float
02E8 | GET_CUTSCENE_TIME | int | int
02F6 | SIN | float | float
02F7 | COS | float | float
02F8 | GET_CAR_FORWARD_X | float | float
02F9 | GET_CAR_FORWARD_Y | float | float
0325 | START_CAR_FIRE | ScriptFire | int
0326 | START_CHAR_FIRE | ScriptFire | int
0327 | GET_RANDOM_CAR_OF_TYPE_IN_AREA | Car | int
032B | CREATE_PICKUP_WITH_AMMO | Pickup | int
0376 | CREATE_RANDOM_CHAR | Char | int
03BC | ADD_SPHERE | Sphere | int
03C0 | STORE_CAR_CHAR_IS_IN_NO_SAVE | Car | int
03D3 | GET_CLOSEST_CAR_NODE_WITH_HEADING | float, float, float, float | float, float, float, float
03DC | ADD_BLIP_FOR_PICKUP | Blip | int
03F3 | GET_CAR_COLOURS | int, int | int, int
0400 | GET_OFFSET_FROM_OBJECT_IN_WORLD_COORDS | float, float, float | float, float, float
0407 | GET_OFFSET_FROM_CAR_IN_WORLD_COORDS | float, float, float | float, float, float
041A | GET_AMMO_IN_CHAR_WEAPON | int | int
0425 | CONVERT_METRES_TO_FEET | float | float
042D | CONVERT_METRES_TO_FEET_INT | int | int
0432 | GET_CHAR_IN_CAR_PASSENGER_SEAT | Char | int
0441 | GET_CAR_MODEL | model_vehicle | int
0454 | GET_DEBUG_CAMERA_COORDINATES | float, float, float | float, float, float
0463 | GET_DEBUG_CAMERA_POINT_AT | float, float, float | float, float, float
046C | GET_DRIVER_OF_CAR | Char | int
046D | GET_NUMBER_OF_FOLLOWERS | int | int
0470 | GET_CURRENT_CHAR_WEAPON | WeaponType | int
0484 | GET_REMOTE_CONTROLLED_CAR | Car | int
0494 | GET_POSITION_OF_ANALOGUE_STICKS | int, int, int, int | int, int, int, int
04A5 | GET_DEAD_CHAR_PICKUP_COORDS | float, float, float | float, float, float
04A6 | CREATE_PROTECTION_PICKUP | Pickup | int
04AE | SET_VAR_INT_TO_CONSTANT | int | int
04AF | SET_LVAR_INT_TO_CONSTANT | int | int
04B8 | GET_CHAR_WEAPON_IN_SLOT | WeaponType, int, model_object | int, int, int
04B9 | GET_CLOSEST_STRAIGHT_ROAD | float, float, float, float, float, float, float | float, float, float, float, float, float, float
04C4 | GET_OFFSET_FROM_CHAR_IN_WORLD_COORDS | float, float, float | float, float, float
04CE | ADD_SHORT_RANGE_SPRITE_BLIP_FOR_COORD | Blip | int
04D3 | GET_NTH_CLOSEST_CAR_NODE | float, float, float | float, float, float
04DD | GET_CHAR_ARMOUR | int | int
04FC | GET_WHEELIE_STATS | int, float, int, float, int, float | int, float, int, float, int, float
0503 | CREATE_SWAT_ROPE | Char | int
0509 | GET_DISTANCE_BETWEEN_COORDS_2D | float | float
050A | GET_DISTANCE_BETWEEN_COORDS_3D | float | float
050F | GET_MAX_WANTED_LEVEL | int | int
0517 | CREATE_LOCKED_PROPERTY_PICKUP | Pickup | int
0518 | CREATE_FORSALE_PROPERTY_PICKUP | Pickup | int
051E | GET_RADIO_CHANNEL | RadioChannel | int
053E | GET_RANDOM_CAR_OF_TYPE_IN_AREA_NO_SAVE | Car | int
0560 | CREATE_RANDOM_CHAR_AS_DRIVER | Char | int
0561 | CREATE_RANDOM_CHAR_AS_PASSENGER | Char | int
0570 | ADD_SHORT_RANGE_SPRITE_BLIP_FOR_CONTACT_POINT | Blip | int
058C | GET_PROGRESS_PERCENTAGE | float | float
059E | FETCH_NEXT_CARD | int | int
059F | GET_OBJECT_VELOCITY | float, float, float | float, float, float
05A4 | GET_ANGLE_BETWEEN_2D_VECTORS | float | float
05A6 | GET_OBJECT_ROTATION_VELOCITY | float, float, float | float, float, float
05A9 | SET_VAR_TEXT_LABEL | string | string
05AA | SET_LVAR_TEXT_LABEL | string | string
05B0 | GET_2D_LINES_INTERSECT_POINT | float, float | float, float
0604 | GET_HEADING_FROM_VECTOR_2D | float | float
060A | LOAD_CHAR_DECISION_MAKER | DecisionMakerChar | int
0613 | GET_CHAR_ANIM_CURRENT_TIME | float | float
0615 | OPEN_SEQUENCE_TASK | Sequence | int
061A | GET_CHAR_ANIM_TOTAL_TIME | float | float
061D | ADD_ATTRACTOR | Attractor | int
0621 | CREATE_CHAR_AT_ATTRACTOR | Char | int
062E | GET_SCRIPT_TASK_STATUS | TaskStatus | int
062F | CREATE_GROUP | Group | int
0646 | GET_SEQUENCE_PROGRESS | int | int
064B | CREATE_FX_SYSTEM | Particle | int
0652 | GET_INT_STAT | int | int
0653 | GET_FLOAT_STAT | float | float
0656 | LIMIT_ANGLE | float | float
0669 | CREATE_FX_SYSTEM_ON_CHAR | Particle | int
066A | CREATE_FX_SYSTEM_ON_CHAR_WITH_DIRECTION | Particle | int
066B | CREATE_FX_SYSTEM_ON_CAR | Particle | int
066C | CREATE_FX_SYSTEM_ON_CAR_WITH_DIRECTION | Particle | int
066D | CREATE_FX_SYSTEM_ON_OBJECT | Particle | int
066E | CREATE_FX_SYSTEM_ON_OBJECT_WITH_DIRECTION | Particle | int
068D | GET_ACTIVE_CAMERA_COORDINATES | float, float, float | float, float, float
068E | GET_ACTIVE_CAMERA_POINT_AT | float, float, float | float, float, float
06A2 | GET_CAR_SPEED_VECTOR | float, float, float | float, float, float
06AC | GET_CHAR_SPEED | float | float
06AE | LOAD_GROUP_DECISION_MAKER | DecisionMakerGroup | int
06B1 | CREATE_SEARCHLIGHT | Searchlight | int
06BE | GET_CAR_ROLL | float | float
06C1 | CREATE_SEARCHLIGHT_ON_VEHICLE | Searchlight | int
06C3 | GET_NUMBER_OF_FIRES_IN_RANGE | int | int
06C4 | ADD_BLIP_FOR_SEARCHLIGHT | Blip | int
06D1 | SET_VAR_TEXT_LABEL16 | string | string
06D2 | SET_LVAR_TEXT_LABEL16 | string | string
06D5 | CREATE_CHECKPOINT | Checkpoint | int
06D8 | CREATE_MISSION_TRAIN | Train | int
06DE | GET_TRAIN_CABOOSE | Car | int
06E5 | GET_AVAILABLE_VEHICLE_MOD | model_object | int
06E6 | GET_VEHICLE_MOD_TYPE | ModSlot | int
06E7 | ADD_VEHICLE_MOD | int | int
06EC | GET_NUM_AVAILABLE_PAINTJOBS | int | int
06F8 | GET_NTH_CLOSEST_CAR_NODE_WITH_HEADING | float, float, float, float | float, float, float, float
0702 | GET_PERCENTAGE_TAGGED_IN_AREA | int | int
073E | GET_RANDOM_CAR_IN_SPHERE_NO_SAVE | Car | int
073F | GET_RANDOM_CHAR_IN_SPHERE | Char | int
075F | GET_NUMBER_OF_ITEMS_IN_SHOP | int | int
0760 | GET_ITEM_IN_SHOP | int | int
0761 | GET_PRICE_OF_ITEM | int | int
076B | GET_ZONE_DEALER_STRENGTH | int | int
076D | GET_ZONE_GANG_STRENGTH | int | int
077D | GET_CAR_PITCH | float | float
077E | GET_AREA_VISIBLE | int | int
0781 | GET_WEAPONTYPE_MODEL | model_object | int
0782 | GET_WEAPONTYPE_SLOT | int | int
0783 | GET_SHOPPING_EXTRA_INFO | int | int
0786 | GET_NUMBER_OF_FIRES_IN_AREA | int | int
078A | GET_TRAIN_CARRIAGE | Car | int
078B | GRAB_ENTITY_ON_WINCH | Char, Car, Object | int, int, int
078C | GET_NAME_OF_ITEM | string | string
0796 | GET_ROPE_HEIGHT_FOR_OBJECT | float | float
0798 | GRAB_ENTITY_ON_ROPE_FOR_OBJECT | Car, Char, Object | int, int, int
07A4 | GET_SEQUENCE_PROGRESS_RECURSIVE | int, int | int, int
07A6 | GET_NEAREST_TAG_POSITION | float, float, float | float, float, float
07A9 | IS_CHAR_IN_ANY_SEARCHLIGHT | Searchlight | int
07AF | GET_PLAYER_GROUP | Group | int
07B0 | GET_LOADED_SHOP | string | string
07B1 | GET_BEAT_PROXIMITY | int, int, int | int, int, int
07C5 | GET_VEHICLE_QUATERNION | float, float, float, float | float, float, float, float
07D0 | GET_CURRENT_DAY_OF_WEEK | int | int
07E4 | GET_MODEL_DIMENSIONS | float, float, float, float, float, float | float, float, float, float, float, float
07E5 | COPY_CHAR_DECISION_MAKER | DecisionMakerChar | int
07E6 | COPY_GROUP_DECISION_MAKER | DecisionMakerGroup | int
07EF | GET_CITY_FROM_COORDS | Town | int
07F6 | GET_GROUP_SIZE | int, int | int, int
0801 | GET_CAMERA_FOV | float | float
0806 | GET_TOTAL_NUMBER_OF_PEDS_KILLED_BY_PLAYER | int | int
080A | GET_LEVEL_DESIGN_COORDS_FOR_OBJECT | float, float, float | float, float, float
080E | GET_CHAR_HIGHEST_PRIORITY_EVENT | int | int
0810 | GET_PARKING_NODE_IN_AREA | float, float, float | float, float, float
0811 | GET_CAR_CHAR_IS_USING | Car | int
0819 | GET_CHAR_HEIGHT_ABOVE_GROUND | float | float
0835 | GET_CURRENT_DATE | int, int | int, int
0839 | GET_OBJECT_ANIM_CURRENT_TIME | float | float
083D | GET_CHAR_VELOCITY | float, float, float | float, float, float
083F | GET_CAR_UPRIGHT_VALUE | float | float
0842 | GET_CITY_PLAYER_IS_IN | Town | int
0843 | GET_NAME_OF_ZONE | string | string
0855 | GET_SOUND_LEVEL_AT_COORDS | float | float
0866 | GET_CLOSEST_STEALABLE_OBJECT | Object | int
0888 | ADD_BLIP_FOR_DEAD_CHAR | Blip | int
0889 | GET_DEAD_CHAR_COORDINATES | float, float, float | float, float, float
089E | GET_RANDOM_CHAR_IN_SPHERE_ONLY_DRUGS_BUYERS | Char | int
089F | GET_PED_TYPE | int | int
08BA | SET_GLOBAL_VAR_BIT_CONST | int | int
08BB | SET_GLOBAL_VAR_BIT_VAR | int | int
08BC | SET_GLOBAL_VAR_BIT_LVAR | int | int
08BD | SET_LOCAL_VAR_BIT_CONST | int | int
08BE | SET_LOCAL_VAR_BIT_VAR | int | int
08BF | SET_LOCAL_VAR_BIT_LVAR | int | int
08D1 | GET_CUTSCENE_OFFSET | float, float, float | float, float, float
08D3 | GET_CURRENT_POPULATION_ZONE_TYPE | int | int
08D4 | CREATE_MENU | Menu | int
08D7 | GET_MENU_ITEM_SELECTED | int | int
08D8 | GET_MENU_ITEM_ACCEPTED | int | int
08E1 | FIND_NUMBER_TAGS_TAGGED | int | int
08E2 | GET_TERRITORY_UNDER_CONTROL_PERCENTAGE | int | int
08E5 | GET_RANDOM_CHAR_IN_SPHERE_NO_BRAIN | Char | int
08EC | GET_VEHICLE_CLASS | int | int
08F1 | GET_NAME_OF_INFO_ZONE | string | string
08F7 | GET_CLOTHES_ITEM | int, int | int, int
0904 | GET_HUD_COLOUR | int, int, int, int | int, int, int, int
091C | GET_USER_OF_CLOSEST_MAP_ATTRACTOR | Char | int
091F | GET_PLANE_UNDERCARRIAGE_POSITION | float | float
0926 | GET_NUMBER_OF_INSTANCES_OF_STREAMED_SCRIPT | int | int
092B | GET_GROUP_MEMBER | Char | int
092E | GET_WATER_HEIGHT_AT_COORDS | float | float
0945 | GET_PLAYER_MAX_ARMOUR | int | int
0947 | SET_CHAR_SAY_CONTEXT | int | int
094B | GET_NAME_OF_ENTRY_EXIT_CHAR_USED | string | string
094C | GET_POSITION_OF_ENTRY_EXIT_CHAR_USED | float, float, float, float | float, float, float, float
0953 | GET_BEAT_TRACK_STATUS | int | int
0956 | FIND_MAX_NUMBER_OF_GROUP_MEMBERS | int | int
0958 | CREATE_SNAPSHOT_PICKUP | Pickup | int
0959 | CREATE_HORSESHOE_PICKUP | Pickup | int
095A | CREATE_OYSTER_PICKUP | Pickup | int
095F | GET_DOOR_ANGLE_RATIO | float | float
0964 | CREATE_MENU_GRID | MenuGrid | int
0966 | GET_CHAR_SWIM_STATE | int | int
096D | GET_CURRENT_CAR_MOD | model_object | int
0978 | COPY_SHARED_CHAR_DECISION_MAKER | DecisionMakerChar | int
097D | GET_NUM_CAR_COLOURS | int | int
0987 | GET_CAR_BLOCKING_CAR | Car | int
0988 | GET_CURRENT_VEHICLE_PAINTJOB | int | int
098B | STRING_CAT16 | string | string
098C | STRING_CAT8 | string | string
098D | GET_CAR_MOVING_COMPONENT_OFFSET | float | float
09A9 | GET_HASH_KEY | int | int
09B2 | GET_RANDOM_CAR_MODEL_IN_MEMORY | model_vehicle, int | int, int
09B3 | GET_CAR_DOOR_LOCK_STATUS | CarLock | int
09C0 | GET_RANDOM_CAR_OF_TYPE_IN_ANGLED_AREA_NO_SAVE | Car | int
09D5 | SET_CHAR_SAY_CONTEXT_IMPORTANT | int | int
09E1 | GET_CAR_MODEL_VALUE | int | int
09E2 | CREATE_CAR_GENERATOR_WITH_PLATE | CarGenerator | int
09E8 | GET_CHAR_AREA_VISIBLE | int | int
09FB | GET_CURRENT_LANGUAGE | int | int
09FD | GET_STRING_WIDTH | int | int
0A08 | GET_STRING_WIDTH_WITH_NUMBER | int | int
0A12 | GET_EXTRA_CAR_COLOURS | int, int | int, int
0A33 | STORE_CAR_CHAR_IS_ATTACHED_TO_NO_SAVE | Car | int
0A39 | GET_PLAYER_IN_CAR_CAMERA_MODE | int | int
0A3E | GET_RANDOM_CHAR_IN_AREA_OFFSET_NO_SAVE | Char | int
0A40 | CREATE_USER_3D_MARKER | User3DMarker | int
0A4A | GET_PC_MOUSE_MOVEMENT | float, float | float, float