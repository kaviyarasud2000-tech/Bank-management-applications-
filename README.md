# Bank-management-applications-

#include <iostream>
#include <fstream>
#include <string>
using namespace std;

class Bank {
private:
    int accountNumber;
    string name;
    double balance;

public:
    void createAccount() {
        cout << "Enter Account Number: ";
        cin >> accountNumber;  
        cin.ignore();
        cout << "Enter Account Holder Name: ";
        getline(cin, name);
        cout << "Enter Initial Balance: ";
        cin >> balance;
        if (balance < 0) {
            cout << "Invalid balance!\n";
            balance = 0;
            return;
        }
        ofstream file("bank.txt", ios::app);
        file << accountNumber << endl;
        file << name << endl;
        file << balance << endl;
        file.close();
        cout << "Account Created Successfully!\n";
    }
    void displayAccount() {
        cout << "\nAccount Number: " << accountNumber;
        cout << "\nAccount Holder: " << name;
        cout << "\nBalance: Rs. " << balance << endl;
    }
    void depositMoney() {
        double amount;
        cout << "Enter Deposit Amount: ";
        cin >> amount;
        if (amount <= 0) {
            cout << "Invalid amount!\n";
            return;
        }
        balance += amount;
        cout << "Money Deposited Successfully!\n";
        displayAccount();
    }
    void withdrawMoney() {
        double amount;
        cout << "Enter Withdrawal Amount: ";
        cin >> amount;
        if (amount <= 0 || amount > balance) {
            cout << "Invalid amount or Insufficient Balance!\n";
            return;
        }
        balance -= amount;
        cout << "Money Withdrawn Successfully!\n";
        displayAccount();
    }
    int getAccountNumber() {
        return accountNumber;
    }
    double getBalance() {
        return balance;
    }
};

void searchAccount() {
    int number;
    bool found = false;
    cout << "Enter Account Number: ";
    cin >> number;
    ifstream file("bank.txt");
    Bank b;
    int acc;
    string holder;
    double amount;
    while (file >> acc) {
        file.ignore();
        getline(file, holder);
        file >> amount;
        if (acc == number) {
            cout << "\nAccount Found!";
            cout << "\nAccount Number: " << acc;
            cout << "\nAccount Holder: " << holder;
            cout << "\nBalance: Rs. " << amount << endl;
            found = true;
            break;
        }
    }
    file.close();
    if (!found)
        cout << "Account Not Found!\n";
}

int main() {
    Bank b;
    int choice;
    do {
        cout << "\n===== BANK MANAGEMENT SYSTEM =====";
        cout << "\n1. Create Account";
        cout << "\n2. Display Account";
        cout << "\n3. Deposit Money";
        cout << "\n4. Withdraw Money";
        cout << "\n5. Search Account";
        cout << "\n6. Exit";
        cout << "\nEnter Your Choice: ";
        cin >> choice;
        switch (choice) {
            case 1:
                b.createAccount();
                break;
            case 2:
                b.displayAccount();
                break;
            case 3:
                b.depositMoney();
                break;
            case 4:
                b.withdrawMoney();
                break;
            case 5:
                searchAccount();
                break;
            case 6:
                cout << "Thank You for Using Bank System!\n";
                break;
            default:
                cout << "Invalid Choice!\n";
        }
    } while (choice != 6);
    return 0;
}
