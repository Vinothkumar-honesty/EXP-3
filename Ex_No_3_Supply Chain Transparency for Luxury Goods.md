<img width="1920" height="1200" alt="Screenshot (162)" src="https://github.com/user-attachments/assets/db023e43-aa42-4f8b-be56-8b0b422ba8f8" /># Aim:
To develop a smart contract that tracks the supply chain of luxury goods, ensuring authenticity.
# Algorithm:
The manufacturer records product creation details on-chain.


The product moves through different supply chain checkpoints.


The ownership of the product can be transferred securely.


Buyers can verify the product’s authenticity.


# Program:
```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract LuxurySupplyChain {
    struct Product {
        string name;
        address currentOwner;
        bool verified;
    }

    mapping(uint256 => Product) public products;

    event ProductRegistered(uint256 productId, string name);
    event OwnershipTransferred(uint256 productId, address newOwner);

    function registerProduct(uint256 productId, string memory name) public {
        require(products[productId].currentOwner == address(0), "Product already registered");
        products[productId] = Product(name, msg.sender, true);
        emit ProductRegistered(productId, name);
    }

    function transferOwnership(uint256 productId, address newOwner) public {
        require(products[productId].currentOwner == msg.sender, "Not the owner");
        products[productId].currentOwner = newOwner;
        emit OwnershipTransferred(productId, newOwner);
    }

    function verifyProduct(uint256 productId) public view returns (string memory, address, bool) {
        Product memory p = products[productId];
        return (p.name, p.currentOwner, p.verified);
    }
}
```
# Expected Output:
A luxury good (e.g., a Rolex watch) is registered on-chain.

<img width="1920" height="1200" alt="Screenshot (158)" src="https://github.com/user-attachments/assets/715e4f06-fa96-47af-86e2-15c430ad66d0" />

Ownership is transferred at every checkpoint.

<img width="1920" height="1200" alt="Screenshot (159)" src="https://github.com/user-attachments/assets/3f094e4a-91cf-419d-9a39-264864e8ebc6" />

Buyers can check the authenticity before purchasing.


# High-Level Overview:
Helps prevent counterfeit luxury goods.
Teaches real-world supply chain use cases.
<img width="1920" height="1200" alt="Screenshot (160)" src="https://github.com/user-attachments/assets/caeb4091-833b-462e-b232-49be4d94acdf" />


# RESULT : 
Thus a smart contract that tracks the supply chain of luxury goods, ensuring authenticity has been done successfully
