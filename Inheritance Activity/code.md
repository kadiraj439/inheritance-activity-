/*******************************************************
  Name:Krish Adiraj
  Class:CISC192
  Instructions:I have uploaded the inheritance example video, the UML diagram, and a partially completed code file. Please review the videos and the code, then complete the remaining implementation. This is a graded activity.

Submit the code on the github (in the markdown format) and upload the link.

Rubric:

The code runs, but the logic is unclear, the file is not correctly formatted in markdown, and the overall style does not meet expectations. 50%

The code runs correctly, the logic is clear, and the comments are well-written and appropriately placed. 100%
*******************************************************/

//
// ===== bankAccount.h =====
//
#ifndef BANKACCOUNT_H
#define BANKACCOUNT_H

#include <iostream>

class bankAccount {
protected:
    int accountNumber{0};
    double balance{0.0};

public:
    bankAccount() = default;
    bankAccount(int accountNumber, double balance);

    virtual ~bankAccount() = default;

    void setAccountNumber(int accountNumber);
    int getAccountNumber() const;
    double getAccountBalance() const;

    virtual void deposit(double amount);
    virtual bool withdraw(double amount);

    virtual void print() const;
};

#endif // BANKACCOUNT_H


//
// ===== bankAccount.cpp =====
//
#include "bankAccount.h"

bankAccount::bankAccount(int accountNumber, double balance)
    : accountNumber(accountNumber), balance(balance) {}

void bankAccount::setAccountNumber(int accountNumber) {
    this->accountNumber = accountNumber;
}

int bankAccount::getAccountNumber() const {
    return this->accountNumber;
}

double bankAccount::getAccountBalance() const {
    return this->balance;
}

void bankAccount::deposit(double amount) {
    if (amount > 0) {
        balance += amount;
    } else {
        std::cerr << "Deposit must be positive.\n";
    }
}

bool bankAccount::withdraw(double amount) {
    if (amount <= 0) {
        std::cerr << "Withdrawal must be positive.\n";
        return false;
    }
    if (amount > balance) {
        return false;
    }
    balance -= amount;
    return true;
}

void bankAccount::print() const {
    std::cout << "Account Number: " << accountNumber << "\n";
    std::cout << "Current Balance: $" << balance << "\n";
}


//
// ===== checkingAccount.h =====
//
#ifndef CHECKINGACCOUNT_H
#define CHECKINGACCOUNT_H

#include "bankAccount.h"

class checkingAccount : public bankAccount {
private:
    double withdrawFee{1.50};

public:
    checkingAccount() = default;
    checkingAccount(int accountNumber, double balance, double fee = 1.50);

    bool withdraw(double amount) override;
    void print() const override;
};

#endif // CHECKINGACCOUNT_H


//
// ===== checkingAccount.cpp =====
//
#include "checkingAccount.h"
#include <iostream>

checkingAccount::checkingAccount(int accountNumber, double balance, double fee)
    : bankAccount(accountNumber, balance), withdrawFee(fee) {}

bool checkingAccount::withdraw(double amount) {
    double total = amount + withdrawFee;

    if (amount <= 0 || total > balance) {
        return false;
    }
    balance -= total;
    return true;
}

void checkingAccount::print() const {
    std::cout << "Account Type: Checking\n";
    bankAccount::print();
    std::cout << "Withdrawal Fee: $" << withdrawFee << "\n";
}


//
// ===== savingsAccount.h =====
//
#ifndef SAVINGSACCOUNT_H
#define SAVINGSACCOUNT_H

#include "bankAccount.h"

class savingsAccount : public bankAccount {
private:
    double interestRate{0.01};

public:
    savingsAccount() = default;
    savingsAccount(int accountNumber, double balance, double interestRate = 0.01);

    void applyInterest();
    bool withdraw(double amount) override;
    void print() const override;
};

#endif // SAVINGSACCOUNT_H


//
// ===== savingsAccount.cpp =====
//
#include "savingsAccount.h"
#include <iostream>

savingsAccount::savingsAccount(int accountNumber, double balance, double interestRate)
    : bankAccount(accountNumber, balance), interestRate(interestRate) {}

void savingsAccount::applyInterest() {
    if (interestRate > 0) {
        balance += balance * interestRate;
    }
}

bool savingsAccount::withdraw(double amount) {
    return bankAccount::withdraw(amount);
}

void savingsAccount::print() const {
    std::cout << "Account Type: Savings\n";
    bankAccount::print();
    std::cout << "Interest Rate: " << interestRate * 100 << "%\n";
}


//
// ===== main.cpp =====
//
#include <iostream>
#include <vector>
#include <memory>
#include "checkingAccount.h"
#include "savingsAccount.h"

int main() {
    std::vector<std::unique_ptr<bankAccount>> accounts;

    accounts.push_back(std::make_unique<checkingAccount>(101, 500.00, 1.50));
    accounts.push_back(std::make_unique<savingsAccount>(202, 1000.00, 0.02));

    std::cout << "=== Initial Accounts ===\n";
    for (const auto &acct : accounts) {
        acct->print();
        std::cout << "---------------------\n";
    }

    accounts[0]->deposit(200.00);
    accounts[0]->withdraw(100.00);

    auto *sav = dynamic_cast<savingsAccount*>(accounts[1].get());
    if (sav) {
        sav->applyInterest();
    }

    std::cout << "\n=== Final Account Status ===\n";
    for (const auto &acct : accounts) {
        acct->print();
        std::cout << "---------------------\n";
    }

    return 0;
}
