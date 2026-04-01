# NFT-badge-system-non-transferable-achievements-solidity
NFT badge system (non‑transferable achievements) solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";

contract BadgeNFT is ERC721 {
    uint256 public nextId;

    constructor() ERC721("BadgeNFT", "BDG") {}

    function award(address to) public {
        _mint(to, nextId++);
    }

    function _transfer(address, address, uint256) internal pure override {
        revert("Non-transferable");
    }
}
