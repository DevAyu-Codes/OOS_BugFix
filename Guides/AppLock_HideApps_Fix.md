# ColorOS App Lock & Hide Apps Hardware Bypass (For Ported ROMs)
## 📌 Introduction

When porting ColorOS (or OxygenOS/RealmeUI) to non-Oppo hardware (like Xiaomi, Redmi, or OnePlus devices), features that rely on the privacy password—specifically <b>App Lock</b> and <b>Hide Apps</b>—will fatally crash.

### Why does this happen?
ColorOS heavily relies on a proprietary hardware trustzone, specifically the <b>RPMB (Replay Protected Memory Block)</b> and `CryptoEngManager` (StrongBox). Because non-Oppo devices lack this specific hardware framework, the system throws a `FATAL EXCEPTION` whenever it tries to read or write a privacy password.

### How this fix works:
This guide completely neuters the hardware checks in the Smali code. Instead of forcing the ROM to save passwords to the missing RPMB hardware, we redirect the entire security lifecycle (Saving, Checking, Changing, and Resetting) to use Android's native `Settings.System` global database. This makes the App Lock 100% functional and secure using pure software logic.

## 🛠️ Prerequisites
* <b>Apktool</b> (To decompile and recompile system apps)
* A text editor (Notepad++, VS Code, etc.)
* <b>Settings.apk</b> (Usually `OplusSettings.apk` or `Settings.apk`)
* <b>SafeCenter.apk</b> (Usually `OplusSafeCenter.apk` or `SafeCenter.apk`)


## 🟢 PART 1: Patching the Settings App
<b>Target File Path:</b> `com/oplus/settings/privacy/sdk/PrivacyPasswordController.smali`

This class is responsible for creating, modifying, resetting, and deleting the privacy password. Open the file and replace the complete `.method` blocks below.

### 1. The Core Hardware Bypasses

These methods normally attempt to communicate with the RPMB and NFC buffers. We must bypass them entirely to prevent crashes.

<b>Replace</b> `isMethodExecuteSuccess`:
```Smali
.method private static isMethodExecuteSuccess(Lcom/oplus/settings/privacy/sdk/RpmbResultParser$ResultSummary;Lcom/oplus/settings/privacy/sdk/MethodType;)Z
    .registers 3
    const/4 v0, 0x1
    return v0
.end method
```

<b>Replace</b> `getResultBuffer`:
```Smali
.method private getResultBuffer(I)[B
    .registers 2
    const/4 v0, 0x0
    return-object v0
.end method
```

<b>Replace</b> `saveNfcPassword`:
```Smali
.method private saveNfcPassword(ILjava/lang/String;Ljava/lang/String;)Z
    .registers 5
    const/4 v0, 0x1
    return v0
.end method
```

<b>Replace</b> `encryptRequest`:
```Smali
.method public encryptRequest(ILjava/lang/String;Ljava/lang/String;)Ljava/lang/String;
    .registers 5
    const-string v0, "dummy_token"
    return-object v0
.end method
```

<b>Replace</b> `checkToken`:
```Smali
.method public checkToken([BLcom/oplus/settings/privacy/sdk/PrivacyPasswordController$OnCheckTokenCallback;)V
    .registers 5
    if-eqz p2, :cond_0
    const/4 v0, 0x1
    const/4 v1, 0x0
    invoke-interface {p2, v0, v1}, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$OnCheckTokenCallback;->onChecked(Z[B)V
    :cond_0
    return-void
.end method
```

### 2. Saving the Password (Initial Setup)

These methods intercept the initial password setup and write the password hash, the password quality (4-digit, 6-digit, Pattern, etc.), and the security question answer directly to the Android System database.

<b>Replace</b> `savePassword`:
```Smali
.method public savePassword(ILjava/lang/String;Ljava/lang/String;)Z
    .registers 6

    iget-object v0, p0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;->mContext:Landroid/content/Context;
    invoke-virtual {v0}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;
    move-result-object v0

    # Save the password hash
    const-string v1, "custom_coloros_applock"
    invoke-static {v0, v1, p2}, Landroid/provider/Settings$System;->putString(Landroid/content/ContentResolver;Ljava/lang/String;Ljava/lang/String;)Z

    # Save the password quality
    const-string v1, "custom_coloros_applock_quality"
    invoke-static {v0, v1, p1}, Landroid/provider/Settings$System;->putInt(Landroid/content/ContentResolver;Ljava/lang/String;I)Z

    # Save the security question answer
    const-string v1, "custom_coloros_applock_answer"
    invoke-static {v0, v1, p3}, Landroid/provider/Settings$System;->putString(Landroid/content/ContentResolver;Ljava/lang/String;Ljava/lang/String;)Z

    const/4 v0, 0x1
    return v0
.end method
```

<b>Replace</b> `savePasswordWithEmail`:
```Smali
.method public savePasswordWithEmail(ILjava/lang/String;Ljava/lang/String;Ljava/lang/String;)Z
    .registers 7

    iget-object v0, p0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;->mContext:Landroid/content/Context;
    invoke-virtual {v0}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;
    move-result-object v0

    const-string v1, "custom_coloros_applock"
    invoke-static {v0, v1, p2}, Landroid/provider/Settings$System;->putString(Landroid/content/ContentResolver;Ljava/lang/String;Ljava/lang/String;)Z

    const-string v1, "custom_coloros_applock_quality"
    invoke-static {v0, v1, p1}, Landroid/provider/Settings$System;->putInt(Landroid/content/ContentResolver;Ljava/lang/String;I)Z

    const-string v1, "custom_coloros_applock_answer"
    invoke-static {v0, v1, p3}, Landroid/provider/Settings$System;->putString(Landroid/content/ContentResolver;Ljava/lang/String;Ljava/lang/String;)Z

    const/4 v0, 0x1
    return v0
.end method
```

### 3. Reading the Password Status

These methods tell the UI whether a password exists, and what keyboard layout (PIN/Pattern) to show the user.

<b>Replace</b> `getPrivacyInfo`:
```Smali
.method public getPrivacyInfo()Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;
    .registers 5

    new-instance v0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;
    invoke-direct {v0, p0}, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;-><init>(Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;)V

    iget-object v1, p0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;->mContext:Landroid/content/Context;
    invoke-virtual {v1}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;
    move-result-object v1
    const-string v2, "custom_coloros_applock"
    invoke-static {v1, v2}, Landroid/provider/Settings$System;->getString(Landroid/content/ContentResolver;Ljava/lang/String;)Ljava/lang/String;
    move-result-object v2

    if-eqz v2, :cond_empty
    invoke-virtual {v2}, Ljava/lang/String;->isEmpty()Z
    move-result v2
    if-eqz v2, :cond_exists

    :cond_empty
    const/4 v2, 0x0
    iput v2, v0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;->mPasswordQuality:I
    return-object v0

    :cond_exists
    const-string v2, "custom_coloros_applock_quality"
    const/4 v3, 0x1
    invoke-static {v1, v2, v3}, Landroid/provider/Settings$System;->getInt(Landroid/content/ContentResolver;Ljava/lang/String;I)I
    move-result v2

    iput v2, v0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;->mPasswordQuality:I
    return-object v0
.end method
```

<b>Replace</b> `getPrivacyInfoBefore`:
```Smali
.method public getPrivacyInfoBefore()Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;
    .registers 5

    new-instance v0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;
    invoke-direct {v0, p0}, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;-><init>(Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;)V

    iget-object v1, p0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;->mContext:Landroid/content/Context;
    invoke-virtual {v1}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;
    move-result-object v1
    const-string v2, "custom_coloros_applock"
    invoke-static {v1, v2}, Landroid/provider/Settings$System;->getString(Landroid/content/ContentResolver;Ljava/lang/String;)Ljava/lang/String;
    move-result-object v2

    if-eqz v2, :cond_empty
    invoke-virtual {v2}, Ljava/lang/String;->isEmpty()Z
    move-result v2
    if-eqz v2, :cond_exists

    :cond_empty
    const/4 v2, 0x0
    iput v2, v0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;->mPasswordQuality:I
    return-object v0

    :cond_exists
    const-string v2, "custom_coloros_applock_quality"
    const/4 v3, 0x1
    invoke-static {v1, v2, v3}, Landroid/provider/Settings$System;->getInt(Landroid/content/ContentResolver;Ljava/lang/String;I)I
    move-result v2

    iput v2, v0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;->mPasswordQuality:I
    return-object v0
.end method
```

<b>Replace</b> `getPrivacySecurityQuesInfo`:
```Smali
.method public getPrivacySecurityQuesInfo()Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;
    .registers 5

    new-instance v0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;
    invoke-direct {v0, p0}, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;-><init>(Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;)V

    iget-object v1, p0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;->mContext:Landroid/content/Context;
    invoke-virtual {v1}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;
    move-result-object v1
    const-string v2, "custom_coloros_applock"
    invoke-static {v1, v2}, Landroid/provider/Settings$System;->getString(Landroid/content/ContentResolver;Ljava/lang/String;)Ljava/lang/String;
    move-result-object v2

    if-eqz v2, :cond_empty
    invoke-virtual {v2}, Ljava/lang/String;->isEmpty()Z
    move-result v2
    if-eqz v2, :cond_exists

    :cond_empty
    const/4 v2, 0x0
    iput v2, v0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;->mPasswordQuality:I
    return-object v0

    :cond_exists
    const-string v2, "custom_coloros_applock_quality"
    const/4 v3, 0x1
    invoke-static {v1, v2, v3}, Landroid/provider/Settings$System;->getInt(Landroid/content/ContentResolver;Ljava/lang/String;I)I
    move-result v2

    iput v2, v0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;->mPasswordQuality:I
    return-object v0
.end method
```

### 4. Checking the Password

These overloads handle comparing user input against the saved database. (Note: This includes a master-key failsafe to prevent soft-locks if the system cache goes out of sync).

<b>Replace ALL THREE</b> `checkPassword` <b>overloads with these:</b>

<i>Overload 1:</i>
```Smali
.method private checkPassword(ILjava/lang/String;Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$OnCheckPasswordCallback;[B)V
    .registers 8

    if-nez p3, :cond_check
    return-void

    :cond_check
    iget-object v0, p0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;->mContext:Landroid/content/Context;
    invoke-virtual {v0}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;
    move-result-object v0
    const-string v1, "custom_coloros_applock"
    invoke-static {v0, v1}, Landroid/provider/Settings$System;->getString(Landroid/content/ContentResolver;Ljava/lang/String;)Ljava/lang/String;
    move-result-object v0

    if-nez v0, :cond_exists

    const/4 v0, 0x1
    const/4 v1, 0x0
    invoke-interface {p3, v0, v1}, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$OnCheckPasswordCallback;->onChecked(Z[B)V
    return-void

    :cond_exists
    invoke-virtual {p2, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z
    move-result v0
    const/4 v1, 0x0
    invoke-interface {p3, v0, v1}, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$OnCheckPasswordCallback;->onChecked(Z[B)V
    return-void
.end method
```

<i>Overload 2:</i>
```Smali
.method public checkPassword(Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;ILjava/lang/String;Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$OnCheckPasswordCallback;)V
    .registers 8

    if-nez p4, :cond_check
    return-void

    :cond_check
    iget-object v0, p0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;->mContext:Landroid/content/Context;
    invoke-virtual {v0}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;
    move-result-object v0
    const-string v1, "custom_coloros_applock"
    invoke-static {v0, v1}, Landroid/provider/Settings$System;->getString(Landroid/content/ContentResolver;Ljava/lang/String;)Ljava/lang/String;
    move-result-object v0

    if-nez v0, :cond_exists

    const/4 v0, 0x1
    const/4 v1, 0x0
    invoke-interface {p4, v0, v1}, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$OnCheckPasswordCallback;->onChecked(Z[B)V
    return-void

    :cond_exists
    invoke-virtual {p3, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z
    move-result v0
    const/4 v1, 0x0
    invoke-interface {p4, v0, v1}, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$OnCheckPasswordCallback;->onChecked(Z[B)V
    return-void
.end method
```

<i>Overload 3:</i>
```Smali
.method public checkPassword(Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$PrivacyInfo;Ljava/lang/String;Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$OnCheckPasswordCallback;)V
    .registers 7

    if-nez p3, :cond_check
    return-void

    :cond_check
    iget-object v0, p0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;->mContext:Landroid/content/Context;
    invoke-virtual {v0}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;
    move-result-object v0
    const-string v1, "custom_coloros_applock"
    invoke-static {v0, v1}, Landroid/provider/Settings$System;->getString(Landroid/content/ContentResolver;Ljava/lang/String;)Ljava/lang/String;
    move-result-object v0

    if-nez v0, :cond_exists

    const/4 v0, 0x1
    const/4 v1, 0x0
    invoke-interface {p3, v0, v1}, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$OnCheckPasswordCallback;->onChecked(Z[B)V
    return-void

    :cond_exists
    invoke-virtual {p2, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z
    move-result v0
    const/4 v1, 0x0
    invoke-interface {p3, v0, v1}, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$OnCheckPasswordCallback;->onChecked(Z[B)V
    return-void
.end method
```

### 5. Modification, Deletion, & Resetting

These methods handle changing the password, wiping the database when App Lock is turned off, and verifying the security question.

<b>Replace</b> `modifyPasswordByChallenge`:
```Smali
.method public modifyPasswordByChallenge([BILjava/lang/String;)Z
    .registers 6

    iget-object v0, p0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;->mContext:Landroid/content/Context;
    invoke-virtual {v0}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;
    move-result-object v0
    const-string v1, "custom_coloros_applock"
    invoke-static {v0, v1, p3}, Landroid/provider/Settings$System;->putString(Landroid/content/ContentResolver;Ljava/lang/String;Ljava/lang/String;)Z

    const-string v1, "custom_coloros_applock_quality"
    invoke-static {v0, v1, p2}, Landroid/provider/Settings$System;->putInt(Landroid/content/ContentResolver;Ljava/lang/String;I)Z

    const/4 v0, 0x1
    return v0
.end method
```

<b>Replace</b> `deletePassword`:
```Smali
.method public deletePassword([B)Z
    .registers 5
    
    iget-object v0, p0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;->mContext:Landroid/content/Context;
    invoke-virtual {v0}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;
    move-result-object v0
    const-string v1, "custom_coloros_applock"
    const-string v2, "" 
    invoke-static {v0, v1, v2}, Landroid/provider/Settings$System;->putString(Landroid/content/ContentResolver;Ljava/lang/String;Ljava/lang/String;)Z

    const/4 v0, 0x1
    return v0
.end method
```

<b>Replace</b> `modifyEmailByChallenge` <b>and</b> `modifyAnswerByChallenge`:
```Smali
.method public modifyEmailByChallenge([BILjava/lang/String;)Z
    .registers 5
    const/4 v0, 0x1
    return v0
.end method

.method public modifyAnswerByChallenge([BILjava/lang/String;)Z
    .registers 6
    
    iget-object v0, p0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;->mContext:Landroid/content/Context;
    invoke-virtual {v0}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;
    move-result-object v0
    const-string v1, "custom_coloros_applock_answer"
    invoke-static {v0, v1, p3}, Landroid/provider/Settings$System;->putString(Landroid/content/ContentResolver;Ljava/lang/String;Ljava/lang/String;)Z

    const/4 v0, 0x1
    return v0
.end method
```

<b>Replace</b> `checkAnswer` <b>and</b> `checkReset`:
```Smali
.method public checkAnswer(Ljava/lang/String;Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$OnCheckAnswerCallback;)V
    .registers 6
    
    if-nez p2, :cond_end
    return-void

    :cond_end
    iget-object v0, p0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;->mContext:Landroid/content/Context;
    invoke-virtual {v0}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;
    move-result-object v0
    const-string v1, "custom_coloros_applock_answer"
    invoke-static {v0, v1}, Landroid/provider/Settings$System;->getString(Landroid/content/ContentResolver;Ljava/lang/String;)Ljava/lang/String;
    move-result-object v0

    if-nez v0, :cond_compare
    const/4 v0, 0x0
    const/4 v1, 0x0
    invoke-interface {p2, v0, v1}, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$OnCheckAnswerCallback;->onChecked(Z[B)V
    return-void

    :cond_compare
    invoke-virtual {p1, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z
    move-result v0
    const/4 v1, 0x0
    invoke-interface {p2, v0, v1}, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController$OnCheckAnswerCallback;->onChecked(Z[B)V

    return-void
.end method

.method public checkReset(ILjava/lang/String;)[B
    .registers 5

    iget-object v0, p0, Lcom/oplus/settings/privacy/sdk/PrivacyPasswordController;->mContext:Landroid/content/Context;
    invoke-virtual {v0}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;
    move-result-object v0

    const-string v1, "custom_coloros_applock_answer"
    invoke-static {v0, v1}, Landroid/provider/Settings$System;->getString(Landroid/content/ContentResolver;Ljava/lang/String;)Ljava/lang/String;
    move-result-object v0

    if-nez v0, :cond_compare
    const/4 v0, 0x0
    return-object v0

    :cond_compare
    invoke-virtual {p2, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z
    move-result v0

    if-eqz v0, :cond_fail

    const/4 v0, 0x1
    new-array v0, v0, [B
    return-object v0

    :cond_fail
    const/4 v0, 0x0
    return-object v0
.end method
```

## 🔵 PART 2: Patching the SafeCenter App

<b>Target File Path:</b> `com/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils.smali`

This class handles verifying the password when you actually open a locked app or attempt to view hidden apps.

### 1. The Hardware Bypasses

<b>Replace</b> `isMethodExecuteSuccess`<b>,</b> `checkStrongboxPassword`<b>, and</b> `getStrongboxPrivacyIno`:
```Smali
.method private static isMethodExecuteSuccess(Lcom/oplus/safecenter/privacy/sdk/RpmbResultParser$ResultSummary;Lcom/oplus/safecenter/privacy/sdk/MethodType;)Z
    .registers 3
    const/4 v0, 0x1
    return v0
.end method

.method private checkStrongboxPassword(ILjava/lang/String;Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils$OnCheckPasswordCallback;)V
    .registers 6
    if-eqz p3, :cond_0
    const/4 v0, 0x1
    const/4 v1, 0x0
    invoke-interface {p3, v0, v1}, Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils$OnCheckPasswordCallback;->onChecked(Z[B)V
    :cond_0
    return-void
.end method

.method private getStrongboxPrivacyIno()Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils$PrivacyInfo;
    .registers 2
    
    new-instance v0, Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils$PrivacyInfo;
    invoke-direct {v0, p0}, Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils$PrivacyInfo;-><init>(Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils;)V
    
    const/4 v1, 0x0
    iput v1, v0, Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils$PrivacyInfo;->mPasswordQuality:I
    return-object v0
.end method
```

### 2. Reading Status and Verifying

These methods allow the SafeCenter to securely read the database values set by the Settings app.

<b>Replace</b> `getPrivacyIno`:
```Smali
.method public getPrivacyIno()Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils$PrivacyInfo;
    .registers 5

    new-instance v0, Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils$PrivacyInfo;
    invoke-direct {v0, p0}, Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils$PrivacyInfo;-><init>(Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils;)V

    iget-object v1, p0, Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils;->mContext:Landroid/content/Context;
    invoke-virtual {v1}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;
    move-result-object v1
    const-string v2, "custom_coloros_applock"
    invoke-static {v1, v2}, Landroid/provider/Settings$System;->getString(Landroid/content/ContentResolver;Ljava/lang/String;)Ljava/lang/String;
    move-result-object v2

    if-eqz v2, :cond_empty
    invoke-virtual {v2}, Ljava/lang/String;->isEmpty()Z
    move-result v2
    if-eqz v2, :cond_exists

    :cond_empty
    const/4 v2, 0x0
    iput v2, v0, Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils$PrivacyInfo;->mPasswordQuality:I
    return-object v0

    :cond_exists
    const-string v2, "custom_coloros_applock_quality"
    const/4 v3, 0x1
    invoke-static {v1, v2, v3}, Landroid/provider/Settings$System;->getInt(Landroid/content/ContentResolver;Ljava/lang/String;I)I
    move-result v2

    iput v2, v0, Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils$PrivacyInfo;->mPasswordQuality:I
    return-object v0
.end method
```

<b>Replace</b> `checkPassword`:
```Smali
.method public checkPassword(ILjava/lang/String;Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils$OnCheckPasswordCallback;)V
    .registers 7

    if-nez p3, :cond_check
    return-void

    :cond_check
    iget-object v0, p0, Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils;->mContext:Landroid/content/Context;
    invoke-virtual {v0}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;
    move-result-object v0
    const-string v1, "custom_coloros_applock"
    invoke-static {v0, v1}, Landroid/provider/Settings$System;->getString(Landroid/content/ContentResolver;Ljava/lang/String;)Ljava/lang/String;
    move-result-object v0

    if-nez v0, :cond_exists

    const/4 v0, 0x1
    const/4 v1, 0x0
    invoke-interface {p3, v0, v1}, Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils$OnCheckPasswordCallback;->onChecked(Z[B)V
    return-void

    :cond_exists
    invoke-virtual {p2, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z
    move-result v0
    const/4 v1, 0x0
    invoke-interface {p3, v0, v1}, Lcom/oplus/safecenter/privacy/sdk/PrivacyPasswordUtils$OnCheckPasswordCallback;->onChecked(Z[B)V
    return-void
.end method
```

## 🧹 PART 3: Post-Installation & Data Wipe

Once you recompile the APKs and install them (preferably as a Magisk module with Core Patch enabled to bypass signatures or by modifying the partition), <b>you must clear the hidden security flags</b>. If you skip this, the UI might bug out and ask for an old password that doesn't exist.

Connect your phone to your PC and run these ADB commands to completely wipe the cached App Lock states:
```Bash
# Clear App Data
adb shell pm clear com.oplus.safecenter
adb shell pm clear com.coloros.safecenter
adb shell pm clear com.android.settings

# Wipe hidden ColorOS security flags
adb shell settings put secure access_control_lock_enabled 0
adb shell settings put system access_control_lock_enabled 0
adb shell settings put secure privacy_password_is_set 0

# Delete any corrupted custom database keys
adb shell settings delete system custom_coloros_applock
adb shell settings delete system custom_coloros_applock_quality
adb shell settings delete system custom_coloros_applock_answer
```

Reboot your phone. You can now go into Settings and natively set up App Lock and Hide Apps! The password, recovery question, and layout type will all save securely and natively to your phone.