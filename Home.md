DATA STRUCTURES AND ALGORITHMS II, 2023-2024
RED RAIN

The DEMO of the game is here:
https://drive.google.com/file/d/1vTb_2_dpRAxUaYDXp0_AqlqIvpILjiaN/view?usp=sharing








Rui Lin, Zihao Zhou, Marti Melcio
STUDENT NUMBERS
29-5-24





PROJECT REPORT TEMPLATE [At most 5000 words in total]
TABLE OF CONTENTS [At least all the sections detailed below]

PROJECT REPORT TEMPLATE 	
TABLE OF CONTENTS	
INTRODUCTION	
Mandatory objectives met	
Desirable objectives met	
Exploratory objectives met	
SOLUTION	
System Architecture	
Error Handling	
Data model design	
Dataset description and processing	
ETHICAL CONSIDERATIONS	
Ethical considerations
REFERENCES	

INTRODUCTION [At most 250 words]
This section should describe the context, problem definition, existing solutions you looked at for inspiration, your proposal and objectives met, and the structure of the report.

For our EDA 2 project, we created a role-playing video game with turn-based combat. We began by seeking inspiration from remarkable games like Final Fantasy for world-building and Pokemon for its combat system (implementation of skills/abilities). Our goal was to develop a simple and clear game that was easy to understand and play, and that accomplished all the objectives we were asked to do. This report starts with the objectives we got requested to do, and how we accomplished them. Then we explain the solution of our video game, where we describe our system architecture, the error handling, data model design, and finally dataset description and processing. We end by explaining the ethical considerations we had during our project. And additionally, the references we used during this project.

PROJECT OBJECTIVES [At most 2500 words]
This section should cover the objectives met by the project. 
Each objective presented in the below subsections should cover the following items:
Overview: Describe how it was implemented. Beyond what was given to you in the guidance document, please indicate the main characteristics of the data structures and algorithms implemented toward this objective and its behavior. This should include:
Which variables were used and for which purpose?
What were the data structures chosen for this objective? What is their expected use?
What was the algorithm chosen for this objective? What is its expected behavior? What about its performance in terms of Big O?
What limitations does the algorithm have? What about its implementation?
What can be improved?
Time: Time required for developing this objective
Location: What code line and which file does this implementation belong to?




Mandatory objectives met 
This subsection should describe which mandatory objectives were implemented by your project following the structure and items presented above.
We spend more than 30 hours to build this objective.


The first one was the creation of a main character, establishing a base hp, atk, def, and an hp_limit we also gave him 4 skills to choose between a big repertory.
typedef struct Character{
    char name[NAME_LENGTH];
    int atk;
    float hp;
   	float hp_limit;                     // constant value, the max hp
    int def;
    Skill skill_array[MAX_SKILL];
    bool is_player;
    Effect active_effects[MAX_ACTIVE_EFFECTS];
} Character;
hp_limit is the initial hp that the character has, it is also known as maximum hp. hp will be used during the battle, the character dies when hp = 0, atk,def these two variables will be used in the function damage(damage,def), this function will calculate the damage that the character dealt.
// Damage calculation - damage vs defense
float damage(float damage, int def){
    return (damage * 100/(100+def));
}
The skill_array holds the skill, it will have at most 4 skills in each battle, there are 8 different types of skill, and each skill has a different value, cooldown, etc.  The user can change the skill he takes in the menu, and the data of the skill is stored in the skill.json file. We created a load_skill function to load the skill from the json file. Since the c programming language doesn't have JSON, we went to github install and put JSON libraries. Active effects is also a part of the skill, the skill like increasing defense, increasing attack, etc. bool is_player is for checking if the character is a player or not. This data structure Characters in character.h file, and the structure Skill,Effect are in skill.h file.
We also created 4 different scenarios, the player needs to complete each one in order to go forward with the story. The game story will be based on a self-created story called Red Rain. The background is in the Middle Ages. Each scenario shows a main text that presents part of the story and asks the player to make a decision. This decision will decide how many enemies there are(1 or 3) during the battle, the player will face in battle immediately after.

We also implemented a graph for the player to be able to go back to a completed scenario in any part of the story. As our game is linear. We use recall memory to go back to the previous scenarios, to make the action more reasonable. We used the graph idea in programming to do this part, which allows the user to go back to the previous scenario. Each scenario has a segment of the story and involves some form of battle or decision-making. Upon completing a scenario (by winning all battles within it), the player can move to any of the adjacent scenarios in the graph. We used the adjacency list method here.

The damage logic is based on the damage * 100/(100+def), for each different skill, we set up the different value, cooldown, etc. The skill has different types, there is a skill for attack, there are some skills that are buff, and there are some skills that heal the hp, so we define the type of each skill it has.
.// Type of skill, target self, target others, single or group...
typedef enum {
    HEAL,
    DAMAGE,
    BUFF,
    DEBUFF
} Skill_type;
Furthermore, there are some skills that are crowd targets, there are some that are single targets, to distinguish better we built.
typedef enum {
    SELF,
    TARGET,
    CROWD_SELF,
    CROWD_TARGET
} Target;

The enemies' stats are in the stats.json function, each type of enemy has a different atk, def, skill, etc. Enemies will use the skill randomly, and each enemy will use his skill every k turn (depending on the difficulty it has).
An example(one type of the enemies) :
        "bullier":{
            "ATK": 50,
            "DEF": 30,
            "HP": 500.0,
            "SKILL_ID1": 0,
            "SKILL_ID2": 1,
            "SKILL_ID3": 2,
            "SKILL_ID4": 3
        },
enemy is an array, it holds the different enemies in the stats.json file. Where SKILL_ID1 or similars, are the identification of the skill, these variables will be used in the load_skill() function, this function loads the skill by using the ID of each skill in the skill_array.

Time Strike is based on the stack idea, the stack will record the skill that the user used, and randomly use a skill from the stack, the random function is rand()%top, where top is an integer that tells the number of elements that are stored in the stack. It allows access to the history of moves executed by the player (which is a stack) and randomly selects the k-th move executed counting from the last one, then executes it again with double power.

We created a battle system by turns, where the player fights versus an enemy and uses the skills chosen previously in order to defeat the opponent. (the enemy also has different skills that are chosen and used randomly). In each scenario the player will fight against different enemies, each time increasing the difficulty. In order to decide who starts the combat, we implemented a  queue that randomly chooses who starts. When the main character's hp is 0, lost the battle.


Desirable objectives met 
This subsection should describe which desirable objectives were implemented by your project following the structure and items presented above.
We spent over 15 hours
We use JSON to store the data of the current state, main character state, an enemy state, since in C we can’t use JSON directly, we install some JSON file from GitHub which allows us to use it.

For the Battle system, we used a queue, because it is turn-based. 
For building Time-Strike we used a stack to record the skill we used, and then once we call this function randomly selects the k-th move executed counting from the last one, then executes it again with double power.
For building the Dictionary that allows tracking the usage count of the player’s abilities, we used Dictionary, Hash code idea.

We Create a Dictionary Structure that allows tracking the usage count of the player's abilities, with their respective entry in the menu. The key would be the name of the ability or skill, and the value, an integer that increments with each use of it.
	
We build a sort based on the heap sort idea to deal with the cooldown of the skills.
Exploratory objectives met 
This subsection should describe which exploratory objectives were implemented by your project following the structure and items presented above.
We spent over 10 hours
In the scenario_txt function, we use printf("\033[2J\033[1;1H"); to improve the UI, this will clear the information that appears in the terminal, by using this command we make the story more readily, and the terminal wouldn’t be so messy. To make players feel involved, we divide each scenario story in each paragraph in the terminal. Users can click the Enter to read the story.

The primary dataset in this context is the save.json file, which stores the current game state. It includes: currentScenarioId: An integer representing the current scenario. character: A JSON object containing character attributes: ATK: Attack power. DEF: Defense power. HP: Health points. SKILL_ID1, SKILL_ID2, SKILL_ID3, SKILL_ID4: Skill identifiers. 

Processing the save.json file is processed in the following steps: Loading: The JSON file is read into a buffer, and parsed into a Game_state structure using the cJSON library. 

Modification: The game state is updated based on the game's logic and user interactions. For example, using a skill may reduce its cooldown and alter the character's HP or other attributes. Saving: The modified game state is serialized back into JSON format and written to the save.json file.

We use ability.txt to store the usage count of the skill, if the user chooses option 5, it will display the skill and usage count.
SOLUTION [At most 1500 words]
This section should dive deep into the solution developed for this project. 
To complete the task “using cJSON” we introduced the cJSON library, but we had no idea how to use the functions correctly, so we went to GitHub, and read the read.me file very carefully, and finally we solved the problem. 

The most errors we have when we are coding is bugs, codes can compile but there are bugs during the execution of the game. The only way to solve this problem is to be very careful and debug time and time again until the bugs die out. A good way to debug is to use a printf function to check line by line.
System Architecture [At most 750 words]
This subsection should include at least a diagram of the system architecture and a description of the main blocks and their functionality.

For the code, we used a total of, 3 .json, 5 txt files, 7 headers, and 7 .c files files. 

About the dictionary, when we build a hash function, we learn the idea from Stackflow, 
here is the link:https://stackoverflow.com/questions/7666509/hash-function-for-string

3 .json files These .json files are for saving and loading the data of characters, and the current game state. To access the .json files, we need the libraries cJSON.h and cJSON.c. These two files come from the author DaveGamble. 
URL of the library[:https://github.com/DaveGamble/cJSON](https://github.com/DaveGamble/cJSON)

5 .txt files, they hold the content of the story, we can load the story by using the scenario_txt(file name) function and the scenario_end_txt(file name). Both functions are in the scenario.c.

character.h/character.c
// Times strike stack, record the used skill in the stack, randomly choose one
typedef struct {
    int top;
    int stack[MAX_STACK_SIZE];
    int time_strike_use;
} Time_strike_stack;


// Data structure of character it holds the basic datas of the characters
typedef struct Character{
    char name[NAME_LENGTH];
    int atk;
    float hp;
    float hp_limit;                     // constant value, the max hp
    int def;
    Skill skill_array[MAX_SKILL];
    bool is_player;
    Effect active_effects[MAX_ACTIVE_EFFECTS]; // increasing ATK/DEF for 2 turn
    AbilityTracker *tracker;
    Time_strike_stack ability_stack;
} Character;


// Create a new enemy
Character* create_new_enemy();


// initialize the enemy's data
void initialize_enemy(int i, Character *enemy);


// initialize the enemy's array(number of enemy in the battle)
void initialize_enemies_array(int id_enemy,Character *enemy[],int number_of_enemies);


// initialize the main character's data
void initialize_main_character(Character *player);

We created a combat .c and .h
A turn-based battle system. For implementing the fight by turns in the game, we needed to implement a total of 6 functions in order to implement the combat. Turn_node ( to initialize a node struct), Turn_queue( to initialize a queue), enqueue (to enqueue node to a queue), Turn_node ( to dequeue node from a queue), combat, enemy_skill_use (select random skill). At the header, we have 2 data structures, Turn_node (It queue with linked list, each node contains a character and keeps track of available skill), and a Turn_queue(Queue struct that contains information for a number of turns and last and first element in the queue).

common.h/.c 
The common.h holds the useful .h file from gcc, and defines the macros.
The common.c holds the useful function that will be used when we are building the game.

game.h/.c
In the game.h we define the structure of GameState, where game.c is the file that deals with the game state, save/load game, etc.

main.h/.c
Execute the game.

scenario.h/.c
These two files deal with the logic that shows the story in the terminal, the navigation in the open world, choosing one option in each scenario, etc.

skill.h/.c
Change skill, load skill, or something related to skill. The dictionary part is also in this file, every time the user uses the skill, will be recorded in the dictionary.
Error Handling [At most 250 words]
This subsection should describe how errors were handled in the project and the reasoning behind.

Since we started to think about the story and translate it into code, we thought that the story could be a linear one, although having different scenarios, the player couldn’t jump to a previously completed scenario. And in Session 3, we saw that we must implement world navigation using graph data, to travel to the scenario the player wanted to. So we had to not only modify the code to implement the graph, but also modify/complement the story with something new to make the story coherent.

We had several compilation errors and a lot of execution errors when we were building the battle system.  In execution errors it has issues like infinite loop, the pointer is pointing to an unknown position,etc.

We had issues that we didn’t include .h file correctly, redefinition happened when we compiled the codes.

Data model design [At most 250 words]
This subsection should include at least a data flow diagram of the solution and its description.

Game State: Represents the current state of the game, including the character's attributes and the current scenario ID. Character: Contains attributes like ATK, DEF, HP, and skill IDs. Skill: Represents a skill with properties like name, description, type, target, value, cooldown, etc.
Dataset description and processing [At most 250 words]
This subsection should include a description of the dataset(s) used, and how they were read and processed.
The primary dataset in this context is the save.json file, which stores the current game state. It includes: currentScenarioId: An integer representing the current scenario. character: A JSON object containing character attributes: ATK: Attack power. DEF: Defense power. HP: Health points. SKILL_ID1, SKILL_ID2, SKILL_ID3, SKILL_ID4: Skill identifiers. 

Processing the save.json file is processed in the following steps: Loading: The JSON file is read into a buffer, and parsed into a Game_state structure using the cJSON library. Modification: The game state is updated based on the game's logic and user interactions. For example, using a skill may reduce its cooldown and alter the character's HP or other attributes. Saving: The modified game state is serialized back into JSON format and written to the save.json file.
ETHICAL CONSIDERATIONS [At most 200 words]
Ethical considerations: 
The authors should ensure that they have written entirely original works, and if the authors have used the work and/or words of others (including the use of Artificial Intelligence), that this has been appropriately cited or quoted and permission has been obtained where necessary.
Proper acknowledgment of the work of others must always be given.

Our story is fully created and written by us, we used an already existing story (created by a member of a group). In order to make the story and game requirements make sense, we had to modify the story a little bit, for example, the story didn't have any enemies, just a character going for adventures, so we had to create all the enemies and make sure that they make sense in the story.

Also, we had some problems with the compilation of the code and execution error, and instead of using AI in order to correct it, we tended to ask the teacher first for some help, which almost always was enough in order to correct the code. We also searched some errors we got on google to find a solution, and learned the idea of these codes, like implementing graphs, dictionaries, etc. 
 
We think that using AI tools, not only can give us some code not working correctly, but also makes us lose control of the code, and then make it more difficult to continue coding. AI is a tool, we should learn how to use it properly.




REFERENCES 
This section should include the references used in the report. These references include any websites, reading material, publications, or books used for inspiration.

https://github.com/DaveGamble/cJSON  

https://www.geeksforgeeks.org/cjson-json-file-write-read-modify-in-c/

https://stackoverflow.com/questions/6673936/parsing-json-using-c
https://mathoflegends.wordpress.com/

https://www.tutorialspoint.com/data_structures_algorithms/stack_program_in_c.htm

[https://www.geeksforgeeks.org/implementation-on-map-or-dictionary-data-structure-in-c/](https://www.tutorialspoint.com/data_structures_algorithms/stack_program_in_c.htm)

[https://www.geeksforgeeks.org/graph-data-structure-and-algorithms/](https://www.tutorialspoint.com/data_structures_algorithms/stack_program_in_c.htm)
https://stackoverflow.com/questions/7666509/hash-function-for-string