**BEFORE YOU TEST ANY EXAMPLES...** don't forget to register the `InvMenuHandler` if you haven't already! Example on how to register `InvMenuHandler`:
```php
class MyPluginMainFile extends PluginBase{

    public function onEnable() : void{
        if(InvMenuHandler::isRegistered()){
            InvMenuHandler::register($this);
        }
    }
}
```

### Server-selector GUI
```php
class ServerSelectorGUI{

    /** @var InvMenu */
    private $menu;

    public function __construct(string $name){
        $this->menu = InvMenu::create(InvMenu::TYPE_CHEST)
            ->readonly()
            ->setName($name)
            ->setListener([$this, "onServerSelectorTransaction"])//you can call class functions this way
            ->onInventoryClose(function(Player $player) : void{
                $player->sendMessage(TextFormat::GREEN . "You are being transferred...");
            });
    }

    public function addServerToList(Item $item, string $address, int $port) : void{
        $nbt = $item->getNamedTag();
        $nbt->setByte("Server", $address . ":" . $port);
        $item->setNamedTagEntry($nbt->getByte("Server"));
        $this->menu->addItem($item);
    }

    public function onServerSelectorTransaction(Player $player, Item $itemClickedOn) : bool{
        $player->transfer(...explode(":", $itemClickedOn->getNamedTag()->getString("Server", "play.onthefallbackserv.er:19132")));
        return true;
    }

    public function sendTo(Player $player) : void{
        $this->menu->send($player);
    }
}

$gui = new ServerSelectorGUI("Server Selector");
$gui->addServerToList(Item::get(Item::DIAMOND_PICKAXE), "play.onmyserverplea.se", 19132);
$gui->addServerToList(Item::get(Item::IRON), "play.onmyserverplea.se", 19133);

/** @var Player $player */
$gui->sendTo($player);
```

### Close an inventory when player clicks an item!
```php
class Example{

    /** @var InvMenu */
    private $menu;

    public function __construct(string $name){
        $this->menu = InvMenu::create(InvMenu::TYPE_CHEST)
            ->readonly()
            ->setName($name)
            ->setListener([$this, "onTransaction"]);
        $this->menu->getInventory()->addItem(Item::get(Item::CHEST)->setCustomName(TextFormat::BOLD . TextFormat::RED . 'CLICK ME!' . TextFormat::RESET);
    }

    public function onTransaction(Player $player, Item $itemTakenOut, Item $itemPutIn, SlotChangeAction $inventoryAction) : bool{
        if(!$itemTakenOut->isNull()){
            $player->removeWindow($inventoryAction->getInventory());
        }
        return true;
    }

    public function sendTo(Player $player) : void{
        $this->menu->send($player);
    }
}

$example = new Example("Take the chest out of me!");

/** @var Player */
$example->sendTo($player);
```

### Recursive GUI inventories!
```php
class Example{

    /** @var InvMenu */
    private $menu1;

    /** @var InvMenu */
    private $menu2;

    public function __construct(string $menu1name, string $menu2name){
        $this->menu1 = InvMenu::create(InvMenu::TYPE_CHEST)
            ->readonly()
            ->setName($menu1name)
            ->setListener([$this, "onUseFirstMenu"]);
        $this->menu1->getInventory()->addItem(Item::get(Item::DIAMOND)->setCustomName(TextFormat::RED . "Click ME!"));

        $this->menu2 = InvMenu::create(InvMenu::TYPE_CHEST)
            ->readonly()
            ->setName($menu2name)
            ->setListener([$this, "onUseSecondMenu"]);
        $this->menu2->getInventory()->addItem(Item::get(Item::GOLD_INGOT)->setCustomName(TextFormat::RED . "Click ME!"));
    }

    public function onUseFirstMenu(Player $player, Item $ia, Item $ib, SlotChangeAction $inventoryAction) : bool{
        $player->removeWindow($inventoryAction->getInventory());
        $this->menu2->send($player);
        return true;
    }

    public function onUseSecondMenu(Player $player, Item $ia, Item $ib, SlotChangeAction $inventoryAction) : bool{
        $player->removeWindow($inventoryAction->getInventory());
        $this->menu1->send($player);
        return true;
    }

    public function sendTo(Player $player) : void{
        $this->menu1->send($player);
    }
}

$example = new Example("Menu #1", "Menu #2");

/** @var Player $player */
$example->sendTo($player);
```

### Trash Can
```php
class Trashcan{

    /** @var InvMenu */
    private static $menu;

    public static function getTrashcanMenu() : InvMenu{
        return self::$menu ?? (self::$menu = self::createMenuInstance());
    }

    private static function createMenuInstance() : InvMenu{
        return InvMenu::create(InvMenu::TYPE_CHEST)
            ->setName("Trash Can")
            ->sessionize()
            ->setInventoryCloseListener(Trashcan::class . "::dispose");
    }

    public static function dispose(Player $player, BaseFakeInventory $inventory) : void{
        $items_count = 0;
        foreach($inventory->getContents() as $item){
            $items_count += $item->getCount();
        }

        if($items_count > 0){
            $inventory->clearAll(false);
            $player->sendMessage("You disposed " . $items_count . " items!");
        }
    }

    public static function send(Player $player) : void{
        self::getTrashMenu()->send($player);
    }
}

/** @var Player $player */
Trashcan::send($player);
```