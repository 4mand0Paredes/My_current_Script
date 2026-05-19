// = CONFIG =
// - MOBILE-SPECIFIC SETTINGS
var isSpeedRunning = false
var isStaffJumping = true
var preferMelee = false
var isPickPocketingWithSkeletonArm = true
var isOnPPKillQuest = true
var useAetherTalisman = false

// - THRESHOLD VALUES
var minCombatDistance = 25
var smiteThreshold = 6
var voidweaverThreshold = 6
var dmgDebuffThreshold = 7
var splashThreshold = 3
var foeArmorThreshold = 50
var fastArmorShieldMax = 14
var strongArmorShieldMax = 26
var maxPickPocketBuffs = 2
var maxOverAvgToExitMult = 1.15
var devourFireRuneThreshold = 3
var devourFireRuneBossThreshold = 10

// - ARSENAL
var splashMeleeWeapon = aether_long_sword dU
var healthRuneA = Vivaldi
var healthRuneB = Víbora
var antiArmorMeleeWeapon = socketed_hammer
var debuffDamageWeapon = poison_long_sword dP
var debuffDoTWeapon = fire_long_sword dF
var debuffChillWeapon = ice_long_sword dI
var magicRangedWeapon = vigor_staff D
var lifeStealMeleeWeapon = false
var lifeStealRangedWeapon = false
var lifeStealShield = vigor_shield ah
var icePillarWeaponA = aether_long_sword dU
var icePillarWeaponB = fire_long_sword dF
var strongArmorShield = Strong Shield
var fastArmorShield = tower_shield
var iceWandA = false
var iceWandB = false
var iceWandBossA = false
var iceWandBossB = false
var stoneHammerA = StunElla +21
var stoneHammerB = socketed_hammer +21

// - DEFAULT EQUIPMENT
var mainWeapon = aether_long_sword dP +21
var mainOffhand = false
var mainTwoHanded = false
var mainShield = strongArmorShield
var mainRanged = repeatiting +21

// - ELEMENTAL WEAPONS
var elemWeapons = [
  mainWeapon,             // NONE
  poison_long_sword D +21,// POISON (vs. Vigor)
  vigor_long_sword D +21, // VIGOR (vs. Aether
  aether_long_sword D +21,// AETHER (vs. Fire)
  fire_long_sword D +21,  // FIRE (vs. Ice)
  ice_long_sword D +21    // ICE (vs. Poison)
]

var elemOffhand = [
  mainOffhand,           // NONE
  poison_long_sword dP,  // POISON (vs. Vigor)
  vigor_long_sword dL,   // VIGOR (vs. Aether)
  aether_long_sword dU,  // AETHER (vs. Fire)
  fire_long_sword dF,    // FIRE (vs. Ice)
  ice_long_sword dI      // ICE (vs. Poison)
]

var elemRanged = [
  mainRanged,            // NONE
  poison_crossbow D,   // POISON (vs. Vigor)
  vigor_crossbow D,       // VIGOR (vs. Aether)
  aether_crossbow D,   // AETHER (vs. Fire)
  fire_crossbow D,     // FIRE (vs. Ice)
  ice_crossbow D       // ICE (vs. Poison)
]

var elemShields = [
  mainShield,            // BASE
  poison_shield ap,            // POISON (vs. Vi
  vigor_shield ah,            // VIGOR (vs. Aeth
  aether_shield au,            // AETHER (vs. Fi
  fire_shield af,            // FIRE (vs. Ice)
  ice_shield ai             // ICE (vs. Poison)
]

// - POTIONS
var locPotions = [
  defensive,   // Rocky Plateau
  vampiric,    // Deadwood Canyon
  lucky,       // Caves of Fear
  vampiric,    // Mushroom Forest
  vampiric,    // Haunted Halls
  strength,    // Boiling Mine
  lucky,       // Icy Ridge
  berserk      // Temple
]

// ---- BOSSES ----
var poisonDebuffThreshold = [
  ^0,    // Dysangelos (Rocky Plateau)
  ^1,    // Poena (Deadwood Canyon)
  ^1,    // Bolesh (Caves of Fear)
  ^0.25, // Morel (Mushroom Forest)
  ^1,    // Pallas (Haunted Halls)
  ^1,    // Bronze Guardian (Boiling Mine)
  ^0.15, // Hrimnir (Icy Ridge)
  ^0.15  // Nagaraja (Temple)
]

var iceDebuffThreshold = [
  ^0.1,  // Dysangelos (Rocky Plateau)
  ^1,    // Poena (Deadwood Canyon)
  ^1,    // Bolesh (Caves of Fear)
  ^0.1,  // Morel (Mushroom Forest)
  ^0.1,  // Pallas (Haunted Halls)
  ^1,    // Bronze Guardian (Boiling Mine)
  ^1,    // Hrimnir (Icy Ridge)
  ^1     // Nagaraja (Temple)
]

var fireDebuffThreshold = [
  ^0.05, // Dysangelos (Rocky Plateau)
  ^1,    // Poena (Deadwood Canyon)
  ^1,    // Bolesh (Caves of Fear)
  ^0.1,  // Morel (Mushroom Forest)
  ^0.05, // Pallas (Haunted Halls)
  ^1,    // Bronze Guardian (Boiling Mine)
  ^0.15, // Hrimnir (Icy Ridge)
  ^0.05  // Nagaraja (Temple)
]

var maskDebuffThreshold = [
  ^0.15, // Dysangelos (Rocky Plateau)
  ^1,    // Poena (Deadwood Canyon)
  ^0.15, // Bolesh (Caves of Fear)
  ^0.15, // Morel (Mushroom Forest)
  ^0.15, // Pallas (Haunted Halls)
  ^1,    // Bronze Guardian (Boiling Mine)
  ^0.15, // Hrimnir (Icy Ridge)
  ^1     // Nagaraja (Temple)
]
// = END CONFIG =

var bardicheActivationDelay = 1
var heavyHammerActivationDelay = 5

var bosses = ["dysangelos", "poena", "bolesh", "morel", "pallas", "bronze_guardian", "yeti", "nagaraja"]
var bossNoDebuffCheck = [false, false, false, false, "phase2", false, false, false]
var locations = ["Rocky Plateau", "Deadwood Canyon", "Caves of Fear", "Mushroom Forest", "Haunted Halls",  "Boiling Mine", "Icy Ridge", "Temple"]
var locElems = ["none",  "none", "poison", "vigor", "aether", "fire", "ice", "poison"]
var elements = ["none", "vigor", "aether", "fire", "ice", "poison"]
var counterElements = ["none", "poison", "vigor",  "aether", "fire", "ice"]
var potions = ["experience","strength","healing","lightning","invisibility","cleansing","berserk","defensive","lucky","vampiric"]
var ingredients = ["wood + wood", "stone + stone", "tar + tar", "bronze + bronze", "wood + stone", "wood + tar", "wood + bronze", "stone + tar", "stone + bronze", "tar + bronze"]
var healingPotions = ["defensive", "vampiric", "cleansing", "healing"]
var offensivePotions = ["strength", "lightning", "berserk", "lucky"]
var defensivePotions = ["invisibility", "cleansing", "defensive"]
var utilityPotions = ["experience"]
var ranges = ["melee", "close", "medium", "ranged", "screen"]
var units = [5, 11, 16, 25, 35]

func isHealingPotion(item)
  for i = 0..(healingPotions.Count() - 1)
    ?item = healingPotions[i]
      return true
  return false

func isOffensivePotion(item)
  for i = 0..(offensivePotions.Count() - 1)
    ?item = offensivePotions[i]
      return true
  return false

func isDefensivePotion(item)
  for i = 0..(defensivePotions.Count() - 1)
    ?item = defensivePotions[i]
      return true
  return false

func Set(key, val)
    storage.Set(key, val)
  return val

func Get(key)
    return storage.Get(key)

func Toggle(key)
  Set(key, !Get(key))
  return Get(key)

func Cycle(key, vals)
  var curVal = Get(key)
  var index = vals.IndexOf(curVal)
  ?index = vals.Count()
    Set(key, vals[0])
  :
    Set(key, vals[index])

func Has(key)
  return storage.Has(key)

func Incr(key)
    storage.Incr(key)

func AddTo(key, num)
    storage.Incr(key, num)

func Init()
  InitSceneVars()
  ?!Has("assignedLeft")
    Set("assignedLeft", false)
    Set("leftPriority", 0)
  ?!Has("assignedBoth")
    Set("assignedBoth", false)
    Set("bothPriority", 0)
  ?!Has("assignedRight")
    Set("assignedRight", false)
    Set("rightPriority", 0)
  ?!Has("isActivating")
    Set("isActivating", false)
  ?!Has("mindFreeze")
    Set("mindFreeze", false)

func getAlt(weaponRef)
  ?weaponRef = false
    return false
  var nameParts = string.Split(weaponRef, " ")
  var altNameParts = []
  for namePart : nameParts
    ?string.IndexOf(namePart, "+") > -1
      altNameParts.Add("-" + namePart)
    :
      altNameParts.Add(namePart)
  var altWeapon = string.Join(" ", altNameParts)
  ?item.GetCount(altWeapon) = 0
    return false
  return altWeapon

var locName
var hpMaxBase
var itemPotion
var buffsString
var debuffsString
var foeString
var foeCount
var foeDistance
var foeDamage
var foeBuffsString
var foeDebuffsString
var counterElement

func InitSceneVars()
  ?loc.begin | loc.loop
    locName = loc.name
    hpMaxBase = maxhp

  itemPotion = item.potion
  buffsString = buffs.string
  debuffsString = debuffs.string
  foeString = foe
  foeCount = foe.count
  foeDistance = foe.distance
  foeDamage = foe.damage
  foeBuffsString = foe.buffs.string
  foeDebuffsString = foe.debuffs.string
  counterElement = getCounterElement()

func Reset(isLocStart)
  InitLeft()
  InitRight()
  InitBoth()
  Set("isActivating", false)

  var mindFreeze = Get("mindFreeze")
  ?mindFreeze
    ?totalTime - mindFreeze > 30
      Set("mindFreeze", false)

  ?isLocStart
    Set("assignedLeft", false)
    Set("leftPriority", 0)
    Set("assignedRight", false)
    Set("rightPriority", 0)
    Set("assignedBoth", false)
    Set("bothPriority", 0)
    Set("mindFreeze", false)

func ActivateItem()
  ?Get("isActivating")
  ^ & [Get("assignedLeft"), Get("assignedRight"), Get("assignedBoth")].Contains(Get("isActivating"))
  ^ & item.CanActivate()
    activate R

func InitLeft()
  var stateWatch = 0
  ?Get("leftPriority") >= 10
    stateWatch = Get("leftPriority") / 10
    ?item.left & Type(item.left.state) = int & item.left.state = stateWatch
      return
    :
      Set("leftPriority", 0)

  ?Get("leftPriority") < 4
    Set("assignedLeft", false)
    Set("leftPriority", 0)

func InitRight()
  var stateWatch = 0
  ?Get("rightPriority") >= 10
    stateWatch = Get("rightPriority") / 10
    ?item.right & Type(item.right.state) = int & item.right.state = stateWatch
      return
    :
      Set("rightPriority", 0)
  ?Get("rightPriority") < 4
    Set("assignedRight", false)
    Set("rightPriority", 0)

func InitBoth()
  var stateWatch = 0
  ?Get("bothPriority") >= 10
    stateWatch = Get("bothPriority") / 10
    ?item.left & Type(item.left.state) = int & item.left.state = stateWatch
      return
    :
      Set("bothPriority", 0)
  ?Get("bothPriority") < 4
    Set("assignedBoth", false)
    Set("bothPriority", 0)

func AssignBoth(itemRef, priority)
  ?priority <= 0
    Set("bothPriority", 0)
    return
  ?Type(itemRef) = "string" & string.Size(itemRef) > 2
    ?item.GetCount(itemRef) = 0
      return
  ?item.right = bardiche & item.GetCooldown("bardiche") > ((30 - bardicheActivationDelay) * 30)
    return
  ?item.right = heavy_hammer & item.GetCooldown("hammer") > ((22 - heavyHammerActivationDelay) * 30)
    return
  ?Get("bothPriority") <= priority & Get("leftPriority") <= priority & Get("rightPriority") <= priority
    AssignLeft("", -1)
    AssignRight("", -1)
    Set("assignedBoth", itemRef)
    Set("bothPriority", priority)

func AssignLeft(itemRef, priority)
  ?priority <= 0
    Set("leftPriority", 0)
    return
  ?Type(itemRef) = "string" & string.Size(itemRef) > 2
    ?item.GetCount(itemRef) = 0
      return
  ?item.right = bardiche & item.GetCooldown("bardiche") > ((30 - bardicheActivationDelay) * 30)
    return
  ?item.right = heavy_hammer & item.GetCooldown("hammer") > ((22 - heavyHammerActivationDelay) * 30)
    return
  ?isTwoHanded(itemRef)
    AssignBoth(itemRef, priority)
  :?Get("leftPriority") <= priority & Get("bothPriority") <= priority
    AssignBoth("", -1)
    Set("assignedLeft", itemRef)
    Set("leftPriority", priority)

func AssignRight(itemRef, priority)
  ?priority <= 0
    Set("rightPriority", 0)
    return
  ?Type(itemRef) = "string" & string.Size(itemRef) > 2
    ?item.GetCount(itemRef) = 0
      return
  ?item.right = bardiche & item.GetCooldown("bardiche") > ((30 - bardicheActivationDelay) * 30)
    return
  ?item.right = heavy_hammer & item.GetCooldown("hammer") > ((22 - heavyHammerActivationDelay) * 30)
    return
  ?Get("rightPriority") <= priority & Get("bothPriority") <= priority
    Set("assignedRight", itemRef)
    Set("rightPriority", priority)

func isValidActivation(param)
  return param & [Get("assignedLeft"), Get("assignedRight"), Get("assignedBoth")].Contains(param)

func AssignActivate(param)
  ?isValidActivation(param)
    Set("isActivating", param)

func EquipItems()
  ?Get("assignedLeft") ! false & Get("leftPriority") > 0 & item.GetCount(Get("assignedLeft")) > 0
    equipL @Get("assignedLeft")@
  ?Get("assignedRight") ! false & Get("rightPriority") > 0 & item.GetCount(Get("assignedRight")) > 0
    equipR @Get("assignedRight")@
  ?Get("assignedBoth") ! false & Get("bothPriority") > 0 & item.GetCount(Get("assignedBoth")) > 0
    equip @Get("assignedBoth")@

func breakBuff(buff)
  var buffParts = string.Split(buff, ":")
  buffParts[2] = int.Parse(buffParts[2])
  buffParts[3] = int.Parse(buffParts[3])
  return [buffParts[1], buffParts[2], buffParts[3]]

func getBuffParts(buffName, buffString)
  var buffStrings = string.split(buffString, ",")
  for buffStr : buffStrings
    var buffParts = string.Split(buffStr, ":")
    ?Type(buffParts) = Type([]) & buffParts.Count() = 4
      ?string.IndexOf(buffParts[1], buffName) > -1
        return [int.Parse(buffParts[2]), int.Parse(buffParts[3])]
  return [0, 0]

func xLookup(val, arr1, arr2)
  ?Type(arr1) ! Type([])
    Set("errorMessage", "'" + arr1 + "' is not an array")
    return false
  ?Type(arr2) ! Type([])
    Set("errorMessage", "'" + arr2 + "' is not an array")
    return false
  var index = arr1.IndexOf(val)
  ?index > -1
    return arr2[index]
  :
    return false

func getBuffCount(buffName)
  return getBuffParts(buffName, buffsString)[0]

func getDebuffCount(buffName)
  return getBuffParts(buffName, debuffsString)[0]

func getFoeDebuffCount(buffName)
  return getBuffParts(buffName, foeDebuffsString)[0]

func getArmor()
  return math.Round((armor * 10) + armor.f) / 10

func isCloseAs(range)
  return foeDistance <= xLookup(range, ranges, units)

func isFarAs(range)
  return foeDistance >= xLookup(range, ranges, units)

func isWithin(rangeA, rangeB)
  var unitA = xLookup(rangeA, ranges, units)
  var unitB = xLookup(rangeB, ranges, units)
  return isInRange(unitA, unitB)

func isInRange(min, max)
  ?foeCount > 0
    ?max > min
      return foeDistance >= min & foeDistance <= max
    :
      return foeDistance >= min

func isInState(stateNum, stateTime)
  return foe.state = stateNum & foe.time >= stateTime

func Dodge(isFreezingDash)
  AssignBoth("mind", 3.5)
  equip mind
  ?isFreezingDash
    Set("mindFreeze", totalTime)

func getEndurance()
  var percentFloat = 0.01
  percentFloat = (1.0 * hp) / (1.0 * maxhp)
  return percentFloat

func getDashShield()
  ?item.GetCount("bash") > 0 & item.GetCooldown("bash") <= 0
  ^& foeString ! poena
  ^& (foeCount > 5
  ^   | (foeString ! immune_to_stun
  ^      & (foeString = boss | foeDamage > 4))
  ^  )
    return "bash"
  :?item.GetCount("dash") > 0
    return "dash"
  :
    return false

func canDash()
  ?!getDashShield()
    return false
  ?Get("isDashBlocked")
    return false
  ?!isFacingBoss()
  ^& (foeCount >= 10 | getEndurance() < 1 | armor < (0.5 * maxarmor))
    return false

  ?Get("mindFreeze")
    return false

  ?isInRange(9, 14) & foeString ! explode
    return getDashShield()
  return false

func isDebuffing(threshold, debuff)
  ?buffsString = berserk | buffsString = lucky | buffsString = strength
    return false
  ?foeBuffsString = protection
    return false
  ?!isCloseAs("close")
    return false

  for i = 0..(bossNoDebuffCheck.Count() - 1)
    ?foeString = bosses[i] & foeString = bossNoDebuffCheck[i]
      return false

  var isBelowThreshold = (foe.hp + foe.armor) <= threshold * (foe.maxhp + foe.maxarmor)

  ?debuff = "damage" & threshold ! 1 & hp < (0.25 * maxhp)
    isBelowThreshold = false

  ?isBelowThreshold
    return false

  ?debuff = "damage"
    return foeDebuffsString ! damage & foeString ! immune_to_debuff_damage
  :?debuff = "dot"
    return foeDebuffsString ! dot
  :?debuff = "chill"
    return getFoeDebuffCount("chill") < 6 & foeString ! immune_to_debuff_chill
  :?debuff = "armor"
    return foe.maxarmor > 50 & foeDebuffsString ! fatigue & item.GetCooldown("hammer") <= 0 & item.CanActivate()
  :?debuff = "feeble"
    return foeDebuffsString ! feeble & item.GetCooldown("mask") <= 0 & item.CanActivate()

func playerPosIsAtLeast(x)
  var screenPos = screen.FromWorldX(pos.x)
  return screenPos >= x

func playerPosIsAtMost(x)
  var screenPos = screen.FromWorldX(pos.x)
  return screenPos <= x

func toSeconds(frameCount)
  return math.Round(frameCount / 30)

func toTime(frameCount)
  var numSeconds = toSeconds(frameCount)
  var numMinutes = math.floor(numSeconds / 60)
  numSeconds -= numMinutes * 60
  var numHours = math.floor(numMinutes / 60)
  numMinutes -= numHours * 60
  ?numHours = 0
    numHours = ""
    ?numMinutes = 0
      numMinutes = ""
  numSeconds = numSeconds + ""
  numMinutes = numMinutes + ""
  numHours = numHours + ""
  ?string.Size(numSeconds) = 1
    numSeconds = "0" + numSeconds
  ?(string.Size(numMinutes) + string.Size(numHours)) > 0
    ?string.Size(numMinutes) = 0
      numMinutes = "00:"
    :?string.Size(numMinutes) = 1
      numMinutes = nu
