# base
How to Mint an ERC-20 Token on Base
# Minting an ERC-20 Token on Base  
This guide shows you how to deploy a basic ERC20 token using OpenZeppelin.

## Code:
pragma solidity ^0.8.20;
import "@openzeppelin/contracts/token/ERC20/ERC20.sol";

contract MyBaseToken is ERC20 {
    constructor() ERC20("MyBaseToken", "MBT") {
        _mint(msg.sender, 1_000_000 * 10**18);
    }
}
