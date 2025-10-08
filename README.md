# github
Q1 palindrome
#include <iostream>
#include <cstring>
#include "FileName.h"
using namespace std;

char* copytoarr(string w,int len)
{

	char* arr = new char[len + 1];

	for (int i = 0; i < len; i++)
	{
		arr[i] = w[i];
	}

	arr[len] = '/0';

	return arr;

}

bool checkpalindrome(char* arr, int len)
{
	
	bool match = false;
	for (int i = 0; i < len; i++)
	{
		if (arr[i] == arr[len - 1 - i])
		{
			match = true;

		}
		else
		{
			return false;

		}
	}

	return match;

}

int main()
{
	int choice;

	do 
	{
		cout << "1.Check word for Palindrome\n";
		cout << "2.Enter 2 or press'ESC' to exit\n";
		cout << "Enter choice: ";
		cin >> choice;

		if (choice == 1)
		{
			string word;
			cout << "Enter the string: ";
			cin >> word;

			int len = word.length();

			char* arr = copytoarr(word, len);

			bool match = checkpalindrome(arr, len);

			if (match == true)
			{
				cout << " Palindrome!" << endl;

			}
			else
			{
				cout << " Not Palindrome!" << endl;
			}

			delete[] arr;

		}
		else if (choice == 2)
		{
			cout << "Exiting Program!!\n";
		}
		else
		{
			cout << "INVALID CHOICE!!\n";

		}

	} while (choice != 2);
	
		

	return 0;

}
