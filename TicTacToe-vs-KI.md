#include <iostream>
#include <stdlib.h>
#include <time.h>

using namespace std;
/*	Entwickler und Autor: DerZankinator alias Daniel K.
	Website: derzankinator.com
	Youtube: www.youtube.com/c/DerZankinator
	Twitch: go.twitch.tv/derzankinator
	Twitter: twitter.com/derzankinator
	Instagram: instagram.com/derzankinator
	Facebook: facebook.com/derzankinator				*/
char field[10];

void singleplayer();
void multiplayer();
void help();
bool checkfull();
bool checkWin(char);
char keyinput(bool x);
void AI(int difficulty);

void clearConsole() //Konsolenclear
{
	system("cls");
}

void resetField()
{
	for(int i = 0; i < 10; i++) //Felderreset
	{
		field[i] = ' ';
	}
}

void menu() //Menü
{
	while(true)
	{
		resetField();
		char inputmenu;
		cout << "\n\n"
			 << "     MENUE\n\n"
			 << "1: Einzelspieler\n"
			 << "2: Multiplayer\n"
			 << "3: Hilfe\n"
			 << "4: Verlassen\n\n\n"
			 << "Eingabe: ";
		cin >> inputmenu;

		if(inputmenu == '1')singleplayer();
		else if(inputmenu == '2')multiplayer();
		else if(inputmenu == '3')help();
		else if(inputmenu == '4' || inputmenu == 'q')return;
		else {clearConsole(); cout << "\nUnbekannte Eingabe!";}
	}
}

void drawField() //Feld
{
	clearConsole();
	cout << "\n\n\n"
		 << "     " << field[1] << " | " << field [2] << " | " << field[3] << endl
		 << "    ...|...|..." << endl
		 << "     " << field[4] << " | " << field [5] << " | " << field[6] << endl
		 << "    ...|...|..." << endl
		 << "     " << field[7] << " | " << field [8] << " | " << field[9] << endl;
}

void singleplayer() //Einzelspieler
{
	clearConsole();
	char input = ' ';
	int difficulty = 0;
	cout << "\n\n\nSchwierigkeit\n\n\n1: Einfach\n\n2: Normal\n\n3: Schwer\n\n";
	cout << "\n\n\nEingabe: ";
	cin >> input;
	switch(input)
	{
		case '1': difficulty = 1; break; //Einfach
		case '2': difficulty = 2; break; //Mittel
		case '3': difficulty = 3; break; //Schwer
		case 'q': return; break;
		default:		cout << "\nUnbekannte Eingabe!"; singleplayer(); break; //Falschangabe
	}

	while(true)
	{
		drawField();
		if(checkWin('O')) //Gewinner KI
		{
			cout << "\nDie KI hat gewonnen!\n\n\n";
			return;
		}
		if(checkfull()) //Unentschieden
		{
			cout << "\nUnentschieden!\n\n";
			return;
		}
		input = keyinput(true); //Beenden
		drawField();
		if(input == 'q')
		{
			return;
		}
		if(checkWin('X')) //Gewinner Mensch
		{
			cout << "\nDer Spieler hat gewonnen!\n\n";
			return;
		}
		AI(difficulty); //KI
	}
}

void multiplayer() //Mehrspieler
{
	char input = ' ';
	bool Spieler1Turn = true;
	while(true)
	{
		drawField();
		if(checkWin('X')) //1.Spieler Siegt
		{
			cout << "\nSpieler 1 hat gewonnen!\n\n";
			return;
		}
		else if(checkWin('O')) //2.Spieler Siegt
		{
			cout << "\nSpieler 2 hat gewonnen!\n\n";
			return;
		}
		if(checkfull()) //Unentschieden
		{
			cout << "Unentschieden!\n\n!";
			return;
		}
		input = keyinput(Spieler1Turn);
		if(input == 'q') //Beenden
		{
			return;
		}
		Spieler1Turn = !Spieler1Turn;
	}

}

void help() //Hilfe / Infos
{
	clearConsole();
	cout << "\n\n\nHilfe\n\nEinzelspieler:\nIm Einzelspielermodus spielst du gegen eine KI\n\nMultiplayer:\nIm Multiplayer spielst du gegen einen anderen Spieler auf dem gleichen Computer. Die Eingaben wechseln zwischen X und O.\nAuch kannst du diesen Modus spielen, wenn du neue Taktiken entwickeln willst, oder einfach nur gegen dich selber spielen willst.\n\nSteuerung:\nUm ein Feld zu waehlen, musst du eine Zahl zwischen 1 und 9 eingeben. Oben rechts ist das erste Feld und unten links das letzte. Es wird immer waagrecht gezaehlt, also von links nach rechts.\n\nHilfe:\nGibt dir alle Informationen bezueglich des Spiel an\n";
	return;
}

char keyinput(bool x) //Eingabenprüfer
{
	while(true)
	{
		cout << "\n\nEingabe: ";
		char input = ' ';
		cin >> input;
		int inputNumber = input - '0';
		if(inputNumber > 9 || inputNumber < 1)
		{
			if(input == 'q')
				return input;
			else
				cout << "\n\nUnbekannte Eingabe!";
		}
		else if(field[inputNumber] != ' ')
		{
			cout << "\nDieses Feld wird schon verwendet!";
		}
		else
		{
			if(x)
				field[inputNumber] = 'X';
			else
				field[inputNumber] = 'O';
			return input;
		}
	}
}

bool checkWin(char sign) //Gewinner?
{
	if(field[1] == sign && field[2] == sign && field[3] == sign || field[1] == sign && field[4] == sign && field[7] == sign || field[1] == sign && field[5] == sign && field[9] == sign || field[2] == sign && field[5] == sign && field[8] == sign || field[3] == sign && field[6] == sign && field[9] == sign || field[3] == sign && field[5] == sign && field[7] == sign || field[4] == sign && field[5] == sign && field[6] == sign || field[7] == sign && field[8] == sign && field[9] == sign)
	{
		return true;
	}
	return false;
}

bool checkfull() //Feld besetzt?
{
	for(int i = 1; i <= 9; i++)
	{
		if(field[i] == ' ')
		{
			return false;
		}
	}
	return true;
}

void AI(int difficulty) //KI
{
	if(checkfull())
	{
		return;
	}

	srand(time(nullptr));

	if(difficulty == 1) //EZ Leicht
	{
		int check = rand() % 3;
		if(check != 1)
		{
		for(int i = 1; i < 10; i++)
			{
				if(field[i] == ' ')
				{
					field[i] = 'O';
					if(checkWin('O'))
					{
						return;
					}
					else
					{
						field[i] = ' ';
					}
				}
			}
		}
		else if(check != 2)
		{
			for(int i = 1; i < 10; i++)
		{
			if(field[i] == ' ')
			{
				field[i] = 'X';
				if(checkWin('X'))
				{
					field[i] = 'O';
					return;
				}
				else
				{
					field[i] = ' ';
				}
			}
		}
	}
	while(true)
		{
			int i = rand() % 9+1;
			if(field[i] == ' ')
			{
				field[i] = 'O';
				return;
			}
		}
	}	
	else if(difficulty == 2) //Mittelschwer
	{
		int check = rand() %6 + 1;
		if(check != 3)
		{
		for(int i = 1; i < 10; i++)
		{
			if(field[i] == ' ')
			{
				field[i] = 'O';
				if(checkWin('O'))
				{
					return;
				}
				else
				{
					field[i] = ' ';
				}
			}
		}
		}
		else if(check !=4)
		{
		for(int i = 1; i < 10; i++)
		{
			if(field[i] == ' ')
			{
				field[i] = 'X';
				if(checkWin('X'))
				{
					field[i] = 'O';
					return;
				}
		else if(check !=5)
		{
		for(int i = 1; i < 10; i++)
		{
			if(field[i] == ' ')
			{
				field[i] = 'X';
				if(checkWin('X'))
				{
					field[i] = 'O';
					return;
				}
				else
				{
					field[i] = ' ';
				}
			}
		}
	}
	while(true)
		{
			int i = rand() % 9+1;
			if(field[i] == ' ')
			{
				field[i] = 'O';
				return;
			}
		}
	}
	else if(difficulty == 3)
	{
		//Schwer
		//Untersuche ob AI gewinnen kann
		for(int i = 1; i < 10; i++)
		{
			if(field[i] == ' ')
			{
				field[i] = 'O';
				if(checkWin('O'))
				{
					return;
				}
				else
				{
					field[i] = ' ';
				}
			}
		}

		//Untersuche ob Spieler gewinnen kann ;D
		for(int i = 1; i < 10; i++)
		{
			if(field[i] == ' ')
			{
				field[i] = 'X';
				if(checkWin('X'))
				{
					field[i] = 'O';
					return;
				}
				else
				{
					field[i] = ' ';
				}
			}
		}

		//Schau ob Feld in der Mitte frei ist, dann setzte ihn dort hin
		int middle = rand() % 4;
		if(field[5] == ' ' && middle != 1)
		{
			field[5] = 'O';
			return;
		}

		//Irgendein feld :/
		while(true)
		{
			srand(time(nullptr));
			int i = rand() % 9+1;
			if(field[i] == ' ')
			{
				field[i] = 'O';
				return;
			}
		}
	}
	else
	{
		return;
	}
}

int main()	{

	menu();

	return 0;
}
