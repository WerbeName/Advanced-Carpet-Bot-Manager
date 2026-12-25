# Advanced Carpet Bot Manager

A comprehensive Minecraft Fabric mod that provides safe and controlled bot management for all players while maintaining server performance and preventing abuse. Compatible with **Minecraft 1.21.10+** and the latest Fabric Carpet mod.

## 🚀 **Quick Start**

### Prerequisites
1. **Minecraft 1.21.10+** with **Fabric Loader 0.17.3+**
2. **Fabric API** (latest version)
3. **Carpet Mod 1.4.186+** (automatically downloaded from JitPack)

### Installation
1. Download the latest `.jar` file from [releases]
2. Place it in your server's or client's `mods/` folder
3. Start Minecraft - the mod will automatically download required dependencies
4. **No additional setup required** - works out of the box!

### 🔓 Permission Levels

| Player Type         | Bot Limit             | Can Use Commands | Can Bypass Limits |
|---------------------|-----------------------|------------------|-------------------|
| **Regular Player**  | Enforced (default: 2) |  Yes             |  No               |
| **Operator (OP 4)** | **Unlimited**         |  Yes             |  Yes              |
| **Admin (OP 2)**    | Enforced              |  Yes + Config    |  No               |

## 🔐 **Permission System**

### 🎮 Built-in Permission Levels (No plugins required!)

The mod uses Minecraft's native permission system and **works perfectly without any permission plugins**:

- **👤 Regular Players**: Can spawn/manage their own bots within limits
- **🛠️ Admins (OP 2+)**: Can configure bot limits and settings
- **⚡ Operators (OP 4)**: Can bypass all bot limits for server administration

### 🔌 LuckPerms Integration (Optional)

For advanced permission management, the mod supports LuckPerms with these nodes:

#### **User Permissions** (Default: `true`)
```
carpetbotrestriction.user.create_own        # Spawn own bots
carpetbotrestriction.user.manipulate_own    # Manage own bots
carpetbotrestriction.user.shadow            # Use shadow command
```

#### **Admin Permissions** (Default: OP level 2+)
```
carpetbotrestriction.config                 # Use config commands
carpetbotrestriction.admin.create_unlimited # Bypass bot limits
carpetbotrestriction.admin.manipulate_all   # Manage all bots
```

### 📝 Permission Examples

**Remove bot access from a player:**
```bash
/lp user <player> permission set carpetbotrestriction.user.create_own false
```

**Give unlimited bots to a trusted player:**
```bash
/lp user <player> permission set carpetbotrestriction.admin.create_unlimited true
```

## ⚙️ **Configuration**

The mod automatically creates a config file at `config/carpetbotrestriction/config.toml`:

```toml
# Global bot limit for all players (operators can bypass this)
defaultMaxBots = 2

# Whether to remove a player's bots when they disconnect
removeBotsOnDisconnect = false
```

### 📊 Per-Player Limits
You can set individual limits for specific players using commands:

```bash
# Set Steve to have 5 bots instead of the default 2
/cbr player Steve maxBots set 5

# Remove Steve's custom limit (back to default 2)
/cbr player Steve maxBots unset
```

These settings are automatically saved and persist across server restarts.

## 🤖 **How Bot Management Works**

### 🏷️ Automatic Naming
- **Player**: `Steve`
- **First bot**: `bot_steve_1`
- **Second bot**: `bot_steve_2`
- **Third bot**: `bot_steve_3`

## 🛠️ **Compatibility & Requirements**

| Component         | Version   | Status           |
|-------------------|-----------|------------------|
| **Minecraft**     | 1.21.10+  |  Required        |
| **Fabric Loader** | 0.17.3+   |  Required        |
| **Fabric API**    | Latest    |  Required        |
| **Fabric Carpet** | 1.4.186+  |  Auto-downloaded |
| **LuckPerms**     | Any       |  Optional        |

## 📄 **License**

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

### 🙏 **Credits**
- **Fabric Team**: For the excellent modding framework
- **Carpet Mod Team**: For the amazing bot system
- **Community**: For feedback, testing, and contributions

---

**Made with ❤️ for the Minecraft community**
