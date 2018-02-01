### Server-selector GUI
```php
class A {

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
        [$ip, $port] = explode(":", $itemClickedOn->getNamedTag()->getString("Server", "play.withinvmenu.plugin:19132"));
        $player->transfer($ip, $port);
        return true;
    }

    public function onCommand(CommandSender $issuer, Command $cmd, string $label, array $args) : bool{
        $this->menu->send($issuer);
        return true;
    }
}
```