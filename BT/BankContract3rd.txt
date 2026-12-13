
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Bank {

    // Store balance for each customer
    mapping(address => uint) public balances;

    // Check whether customer has created an account
    mapping(address => bool) public accountExists;

    // Create bank account
    function createAccount() public {
        require(!accountExists[msg.sender], "Account already exists");

        accountExists[msg.sender] = true;
    }

    // Deposit money
    function deposit() public payable {
        require(accountExists[msg.sender], "Create account first");
        require(msg.value > 0, "Deposit amount must be greater than zero");

        balances[msg.sender] += msg.value;
    }

    // Withdraw money
    function withdraw(uint amount) public {
        require(accountExists[msg.sender], "Account does not exist");
        require(amount > 0, "Amount must be greater than zero");
        require(amount <= balances[msg.sender], "Insufficient balance");

        balances[msg.sender] -= amount;

        (bool success, ) = payable(msg.sender).call{value: amount}("");
        require(success, "Transfer failed");
    }

    // Show customer balance
    function showBalance() public view returns (uint) {
        return balances[msg.sender];
    }
}
