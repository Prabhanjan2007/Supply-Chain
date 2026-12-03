# Aim:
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


Ownership is transferred at every checkpoint.


Buyers can check the authenticity before purchasing.


# High-Level Overview:
Helps prevent counterfeit luxury goods.

Teaches real-world supply chain use cases.


# OUTPUT :

<img width="1600" height="850" alt="WhatsApp Image 2026-12-03 at 12 15 31 (1)" src="https://github.com/user-attachments/assets/841fe35a-0924-47c1-9dc1-91a9153fabc8" />
<img width="1600" height="850" alt="WhatsApp Image 2026-12-03 at 12 15 31" src="https://github.com/user-attachments/assets/8c6c2c3e-0957-45f3-84e3-b44d09dcec1a" />
<img width="1600" height="850" alt="WhatsApp Image 2026-12-03 at 12 15 32" src="https://github.com/user-attachments/assets/549e5abb-35a8-4841-b151-e9f512939f23" />



# RESULT : 

Successfully developed a smart contract that tracks the supply chain of luxury goods, ensuring authenticity.
