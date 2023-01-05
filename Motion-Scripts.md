To create a motion script associated to a block imagem:

Note that if a file with the name of image and extension .pas has found, will be executed has a pascal script, with some especial functions and procedures provided by the internal motion engine.

![image](https://user-images.githubusercontent.com/36503891/210795757-3868c0f7-d638-4c31-b2dd-caec0402291b.png)

In this scripts we write a program (like a classic pascal console application) then uses especial functions and procedures:

* born(): Init the script in trhe engine and return the ID that need to be passed into another functions.
* read(): REad a propert integer by name
* log(): Send a log message to game (has showed in command log in main window)
* putBlock(): put a block in the current position
* pickBlock(): pick a block in the current position
* move(): Move to x,y,z position

Note: If you insert dummy functions and methos on top of script, the sintaxe can be tested in
https://www.onlinegdb.com/online_pascal_compiler

This is then empty functions (and a uses to use IntToStr() procedure):

    Uses sysutils;
    
    function born: integer; begin WriteLn('born!'); exit(0); end;
    procedure log(const blockId: integer; const msg: string); begin WriteLn(msg); end;
    function read(const blockId: integer; const prop: string): integer; begin WriteLn('read ', prop); exit(0); end;
    procedure sleep(const blockId: integer; const time: integer); begin WriteLn('sleep ', time); end;
    procedure move(const blockId: integer; const x, y, z: integer); begin WriteLn('move ', x, ',', y, ',', z); end;
    function readBlock(const blockId: integer; const x, y, z: integer): integer; begin WriteLn('read block ', x, ',', y, ',', z); exit(0); end;
    procedure putBlock(const blockId: integer; const blockIndex: integer); begin WriteLn('put block ', blockIndex); end;
    procedure pickBlock(const blockId: integer); begin; WriteLn('pick block'); end;


Example 1:


    program l;
    
    const
      C_COUNT = 5;
    
    var
      i, id, x, y, z, blockid: integer;
      
    begin
      id := born;
      
      x := read(id, 'x');
      y := read(id, 'y');
      z := read(id, 'z');
      blockid := read(id, 'blockid');
      
      log(id, 'Hello Thomas!! A born today!! at x: ' + IntToStr(x) + ', y: ' + IntToStr(y) + ', z: ' + IntToStr(z));
    
    
      for i := 0 to C_COUNT - 1 do
    	begin
          putBlock(id, blockid);
    	  x := x + 1;
          move(id, x, y, z);
    	end;
    
    	log(id, '*** I am Done! My presure!!');
    
    end.
