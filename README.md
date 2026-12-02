#					![image](simge.png)
#					ovTema

## Benioku-TR

Burda benim yaptığım simge, gtk ve quickshell teması vardır. Winuxicons projesinden geri gelir…

### Benim temamın yararları
1. Kolay dfüzenlemebilir (64 Pixel)
2. Png dosyaları yani svg kabusu yok
3. Gerçek uygulama simgeleri (Hem istemiyorum hemde zamanım yok.)
4. İmleç, GTK ve Quickshell dokuları dahil.

### Nasıl indirilir?
Bunu ~/.local/share/icons a gtk temasını ~/.local/share/themes'e bide Quickshell dokularını ~/.config/quickshell e koyarsanız yeterli olacaktır.

### Fare teması Nasıl derlenir???

Fare dokularını derlemek için xcursorgen gereklidir. Kurduktan sonra bu komutları girin;

$ 'echo "64 10 5 [isim].png" > [isim].cursor'
$ xcursorgen ''[isim].cursor [isim]'

## Readme-EN

Here are my own themes including my icon, gtk and quickshell theme by me. Recoverying wInuxcons project…

### Benefits of this icon theme;
1. Easy editable (64 pixels only)
2. Png files so no .svg nonsense
3. Honest app icons (both i don't have the wantage and time to do that)
4. Includes cursor,GTK and Quickshell themes.

### How to install?
Just put this on ~/.local/share/icons folder for the icon theme ~/.local/share/themes for gtk theme and ~/.config/quickshell for Quickshell theme

### How to build the cursor theme

Xcursorgen is required for building the cursors. After installing it run these commands below;

$ 'echo "64 10 5 [name].png" > [name].cursor'
$ xcursorgen ''[name].cursor [name]'