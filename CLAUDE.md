# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the EET Fixpack, a mod for the Enhanced Edition Trilogy (EET) for Baldur's Gate Enhanced Edition games. It's a WeiDU-based mod that provides various fixes and improvements for the EET installation.

## Architecture

The project is structured as a WeiDU mod with the following key components:

- **EET_Fix.tp2**: Main mod installation script that defines all fixes and components
- **Game Resource Files**: Various BAF (scripting), CRE (creature), ITM (item), and other game resource files
- **Language Support**: English and Russian localization files in respective directories
- **setup-EET_Fix.exe**: WeiDU installer executable for Windows

## Key Files and Structure

- `EET_Fix/EET_Fix.tp2` - Core mod definition and installation logic
- `EET_Fix/english/Setup.tra` - English text strings and descriptions
- `EET_Fix/russian/Setup.tra` - Russian text strings and descriptions
- `EET_Fix/*.baf` - Behavioral script files for various game areas and characters
- `EET_Fix/*.cre` - Creature definition files
- `EET_Fix/*.itm` - Item definition files

## Mod Components

The fixpack addresses multiple issues including:
- Black Pit creature fixes
- Chapter transition safety improvements
- Area polygon corrections
- NPC behavior fixes
- Item corrections
- Compatibility patches for other mods (Drizzt Saga, Sandrah NPC)

## Installation

Users install this mod using WeiDU by running the setup executable in their game directory. The mod automatically detects EET installation and applies fixes accordingly.

## Development Notes

- This is a binary resource mod - most files are game-specific binary formats
- Text modifications use WeiDU's string reference system (@1, @2, etc.)
- Language support is handled through .tra files
- Conditional installations use WeiDU's ACTION_IF and FILE_EXISTS_IN_GAME checks
- The mod includes compatibility checks for other popular mods

## Common Commands

Since this is a WeiDU mod project, typical development involves:
- Editing .tp2 files for installation logic
- Modifying .tra files for text strings
- Testing installations in game environments
- Using WeiDU tools for debugging mod installations