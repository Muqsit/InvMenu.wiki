### Server-selector GUI
```php
class Example {

    /** @var InvMenu */
    private $menu;

    public function __construct(){
        $this->menu = InvMenu::create(InvMenu::TYPE_CHEST)
            ->readonly()
            ->setName("Server Selector")
            ->setListener([$this, "onServerSelectorTransaction"])//you can call class functions this way
            ->onInventoryClose(function(Player $player) : void{
                $player->sendMessage(TextFormat::GREEN."You are being transferred...");
            });

        $this->menu->getInventory()->addItem($this->createServerSelector(Item::get(Item::DIAMOND_PICKAXE), "play.onmyserverplea.se", 19132));
        $this->menu->getInventory()->addItem($this->createServerSelector(Item::get(Item::IRON), "play.onmyserverplea.se", 19133));
    }

    public function createServerSelector(Item $item, string $address, int $port) : Item{
        $nbt = $item->getNamedTag();
        $nbt->setByte("Server", $address.":".$port);
        $item->setNamedTagEntry($nbt->getByte("Server"));
        return $item;
    }

    public function onServerSelectorTransaction(Player $player, Item $itemClickedOn) : bool{
        $player->transfer(...explode(":", $itemClickedOn->getNamedTag()->getString("Server", "play.onthefallbackserv.er:19132")));
        return true;
    }

    public function onCommand(CommandSender $issuer, Command $cmd, string $label, array $args) : bool{
        $this->menu->send($issuer);
        return true;
    }
}
```

### Recursive GUI inventories!
```php
class Example {

    /** @var InvMenu */
    private $menu1;

    /** @var InvMenu */
    private $menu2;

    public function __construct(){
        $this->menu1 = InvMenu::create(InvMenu::TYPE_CHEST)
            ->readonly()
            ->setName("Menu #1")
            ->setListener([$this, "onUseFirstMenu"]);
        $this->menu1->getInventory()->addItem(Item::get(Item::DIAMOND)->setCustomName(TextFormat::RED."Click ME!"));

        $this->menu2 = InvMenu::create(InvMenu::TYPE_CHEST)
            ->readonly()
            ->setName("Menu #2")
            ->setListener([$this, "onUseSecondMenu"]);
        $this->menu2->getInventory()->addItem(Item::get(Item::GOLD_INGOT)->setCustomName(TextFormat::RED."Click ME!"));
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

    public function onCommand(CommandSender $issuer, Command $cmd, string $label, array $args) : bool{
        $this->menu1->send($issuer);
        return true;
    }
}
```