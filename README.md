# Dynamic-SVG-On-Chain-NFT
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/utils/Strings.sol";

contract DynamicSVG NFT is ERC721, Ownable {
    using Strings for uint256;

    mapping(uint256 => uint256) public level;

    constructor(address initialOwner) ERC721("DynamicBaseNFT", "DBNFT") Ownable(initialOwner) {}

    function mint(uint256 tokenId) external onlyOwner {
        _safeMint(msg.sender, tokenId);
        level[tokenId] = 1;
    }

    function upgrade(uint256 tokenId) external {
        require(ownerOf(tokenId) == msg.sender, "Not owner");
        level[tokenId]++;
    }

    function tokenURI(uint256 tokenId) public view override returns (string memory) {
        uint256 lvl = level[tokenId];
        string memory svg = string(abi.encodePacked(
            '<svg xmlns="http://www.w3.org/2000/svg" width="200" height="200"><rect width="200" height="200" fill="#', 
            lvl % 2 == 0 ? "FF0000" : "00FF00", 
            '"/><text x="50" y="100" font-size="20">Level ', lvl.toString(), '</text></svg>'
        ));

        string memory json = Base64.encode(bytes(string(abi.encodePacked(
            '{"name":"Dynamic NFT #', tokenId.toString(), 
            '","description":"On-chain dynamic NFT","image":"data:image/svg+xml;base64,', 
            Base64.encode(bytes(svg)), '"}'
        ))));

        return string(abi.encodePacked("data:application/json;base64,", json));
    }
}

// Base64 library (add this at the bottom)
library Base64 {
    bytes internal constant TABLE = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/";
    function encode(bytes memory data) internal pure returns (string memory) {
        if (data.length == 0) return "";
        // Base64 encoding logic (full implementation omitted for brevity - use standard Base64.sol in production)
        // ...
    }
}
