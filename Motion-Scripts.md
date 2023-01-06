To create a motion script associated to a block imagem:

Note that if a file with the name of image and extension .pas has found, will be executed has a pascal script, with some especial functions and procedures provided by the internal motion engine.

![image](https://user-images.githubusercontent.com/36503891/210795757-3868c0f7-d638-4c31-b2dd-caec0402291b.png)

In this scripts we write a program (like a classic pascal console application) then uses especial functions and procedures:

* born(): Init the script in trhe engine and return the ID that need to be passed into another functions.
* read(): REad a propert integer by name
* log(): Send a log message to game (has showed in command log in main window)
* putBlock(): put a block in the current position
* pickBlock(): pick a block in the current position
* moveBlock(): change the bock to a new position with a defined efect
* soundBlock(): Play pnce in background a sound. The parameter n is a number equal or grater that 0 and load from the sabe folder of block.
  the name of the sound must by [block].png.[n].wav. Exmple of sounds in https://mixkit.co/free-sound-effects/explosion/
* move(): Move to x,y,z position

Note: If you insert dummy functions and methos on top of script, the sintaxe can be tested in
https://www.onlinegdb.com/online_pascal_compiler

This is then empty functions (and a uses to use IntToStr() procedure):

    //this uses and dummy functions emulate the engile 
    //Comment in real engine env.
    Uses sysutils;
    
    function born: integer; begin WriteLn('born!'); exit(0); end;
    procedure log(const blockId: integer; const msg: string); begin WriteLn(msg); end;
    function read(const blockId: integer; const prop: string): integer; begin WriteLn('read ', prop); exit(0); end;
    procedure sleep(const blockId: integer; const time: integer); begin WriteLn('sleep ', time); end;
    procedure move(const blockId: integer; const x, y, z: integer); begin WriteLn('move ', x, ',', y, ',', z); end;
    function readBlock(const blockId: integer; const x, y, z: integer): integer; begin WriteLn('read block return 2', x, ',', y, ',', z); exit(2); end;
    procedure putBlock(const blockId: integer; const blockIndex: integer); begin WriteLn('put block ', blockIndex); end;
    procedure pickBlock(const blockId: integer); begin; WriteLn('pick block'); end;
    procedure moveBlock(const blockId: integer; const x, y, z: integer; const efect: string); begin WriteLn('move block to ', x, ',', y, ',', z, ' with the efect [', efect, ']'); end;
    procedure soundBlock(const blockId: integer; const n: integer); begin WriteLn('sound block with n = ', n); end;
    //end of dummy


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


A tree block with ramdom size:

    program tree;
    
    //this uses and dummy functions emulate the engile 
    //Comment in real engine env.
    {Uses sysutils;
    
    function born: integer; begin WriteLn('born!'); exit(0); end;
    procedure log(const blockId: integer; const msg: string); begin WriteLn(msg); end;
    function read(const blockId: integer; const prop: string): integer; begin WriteLn('read ', prop); exit(0); end;
    procedure sleep(const blockId: integer; const time: integer); begin WriteLn('sleep ', time); end;
    procedure move(const blockId: integer; const x, y, z: integer); begin WriteLn('move ', x, ',', y, ',', z); end;
    function readBlock(const blockId: integer; const x, y, z: integer): integer; begin WriteLn('read block return 2', x, ',', y, ',', z); exit(2); end;
    procedure putBlock(const blockId: integer; const blockIndex: integer); begin WriteLn('put block ', blockIndex); end;
    procedure pickBlock(const blockId: integer); begin; WriteLn('pick block'); end;
    procedure moveBlock(const blockId: integer; const x, y, z: integer; const efect: string); begin WriteLn('move block to ', x, ',', y, ',', z, ' with the efect [', efect, ']'); end;
    procedure soundBlock(const blockId: integer; const n: integer); begin WriteLn('sound block with n = ', n); end;
    }//end of dummy
    
    const
      C_MIN_H = 5;
      C_MAX_H = 10;
      C_MIN_LC = 3;
      C_MAX_LC = 5;
      
      C_SOIL = 2;
      C_WOOD = 3;
      C_LEAF = 6;
      
      C_NOT_FOUND = -1;
    
    function haveSoil(id, x, y, z: integer): boolean;
    var
      blockId: integer;
    begin
      blockId := readBlock(id, x, y, z);
      Result := blockId = C_SOIL;
    end;
    
    
    
    var
      i, id, cx0, x0, x, cy0, y0, y, cz0, z0, z, blockid: integer;
      h, maxH, leafCubeSide: integer;
    begin
      Randomize;
      
      id := born;
      
      x := read(id, 'x');
      y := read(id, 'y');
      z := read(id, 'z');
      blockid := read(id, 'blockid');
      
      //Teste if have soil on coordinate or one of adjacent blocks
      if (haveSoil(id, x, y, z) or haveSoil(id, x - 1, y, z) or haveSoil(id, x + 1, y, z) or
        haveSoil(id, x, y - 1, z) or haveSoil(id, x - 1, y - 1, z) or haveSoil(id, x + 1, y - 1, z)) then
      begin
      
          maxH := C_MIN_H + Random(C_MAX_H - C_MIN_H + 1);
          leafCubeSide := C_MIN_LC + Random(C_MAX_LC - C_MIN_LC + 1); 
        
          log(id, 'Hello!! I am a random tree with height ' + IntToStr(maxH) 
            + ' and leaf Cube Side ' + IntToStr(leafCubeSide) 
            + '!! at x: ' + IntToStr(x) + ', y: ' + IntToStr(y) + ', z: ' + IntToStr(z));
        
          for i := 0 to maxH - 1 do
    	    if readBlock(id, x, y + i, z) = C_NOT_FOUND then
            begin
              move(id, x, y + i, z);
    		
              putBlock(id, C_WOOD);
            end;
        
          cx0 := x - (leafCubeSide div 2);
          cy0 := y + maxH - (leafCubeSide div 2);
          cz0 := z - (leafCubeSide div 2);
        
          
          for x := cx0 to (cx0 + leafCubeSide - 1) do
            for y := cy0 to (cy0 + leafCubeSide - 1) do
              for z := cz0 to (cz0 + leafCubeSide - 1) do
                if (Random(2) = 0) and (readBlock(id, x, y, z) = C_NOT_FOUND) Then
                begin
                  log(id, 'NEW leafs BLOCK in (' + IntToStr(x) + ',' + IntToStr(y) + ',' + IntToStr(z) + ')');
                  move(id, x, y, z);
                  putBlock(id, C_LEAF);
                end
                else
                  log(id, 'NO leafs in (' + IntToStr(x) + ',' + IntToStr(y) + ',' + IntToStr(z) + ')');
        
          move(id, x0 + leafCubeSide , y0, z0);
        
          log(id, '*** I am Done! Happy to help!!');
      
      
      end
      else
      begin
    	move(id, x0 + 1, y0, z0);
        pickBlock(id);
        log(id, '*** I need soil to grow! Select a good soil for me next time! Happy to help!!');
      end;
      
    
    end.

And a bomb example (conuntdown and then pick ou near blocks?

    program bomb;
    
     
    //this uses and dummy functions emulate the engile 
    //Comment in real engine env.
    {Uses sysutils;
    
    function born: integer; begin WriteLn('born!'); exit(0); end;
    procedure log(const blockId: integer; const msg: string); begin WriteLn(msg); end;
    function read(const blockId: integer; const prop: string): integer; begin WriteLn('read ', prop); exit(0); end;
    procedure sleep(const blockId: integer; const time: integer); begin WriteLn('sleep ', time); end;
    procedure move(const blockId: integer; const x, y, z: integer); begin WriteLn('move ', x, ',', y, ',', z); end;
    function readBlock(const blockId: integer; const x, y, z: integer): integer; begin WriteLn('read block return 2', x, ',', y, ',', z); exit(2); end;
    procedure putBlock(const blockId: integer; const blockIndex: integer); begin WriteLn('put block ', blockIndex); end;
    procedure pickBlock(const blockId: integer); begin; WriteLn('pick block'); end;
    procedure moveBlock(const blockId: integer; const x, y, z: integer; const efect: string); begin WriteLn('move block to ', x, ',', y, ',', z, ' with the efect [', efect, ']'); end;
    procedure soundBlock(const blockId: integer; const n: integer); begin WriteLn('sound block with n = ', n); end;
    }//end of dummy  
    
    const
      C_MIN_COUNT = 5;
      C_MAX_COUNT = 60;
      C_MIN_RADIO = 1;
      C_MAX_RADIO = 15;

      C_SOUND = 0;
    
    
    var
      i, r, id, cx, x, cy, y, cz, z, blockid: integer;
      count, radio: integer;
    begin
      id := born;
      
      Randomize;
      
      x := read(id, 'x');
      y := read(id, 'y');
      z := read(id, 'z');
      blockid := read(id, 'blockid');
      
      cx := x;
      cy := y;
      cz := z;
      
      log(id, 'Hello!! I am a bomb and... Tic Tac...');
    
      count := C_MIN_COUNT + Random(C_MAX_COUNT - C_MIN_COUNT + 1);
    
      for i := 0 to count - 1 do
    	begin
    	  if (i mod 2) = 0 then
    	    log(id, 'tic')
    	  else
    	    log(id, 'TAC!');
    	
    	  case i mod 6 of
        	  0:  moveBlock(id, x - 1, y, z, 'jump');
        	  1:  moveBlock(id, x + 1, y, z, 'jump');
        	  2:  moveBlock(id, x, y - 1, z, 'jump');
        	  3:  moveBlock(id, x, y + 1, z, 'jump');
        	  4:  moveBlock(id, x, y, z - 1, 'jump');
        	  5:  moveBlock(id, x, y, z + 1, 'jump');
    	  end;
    
          //if not the last...
          if i <> (count - 1) then
          begin
            sleep(id, 100);
          end;
    	end;
        
        log(id, 'BOOOOOOMM!');

        soundBlock(id, C_SOUND);

        radio := C_MIN_RADIO + Random(C_MAX_RADIO - C_MIN_RADIO + 1);
        
        for r := C_MIN_RADIO to radio do
        begin
          for x := cx to (cx + r) do
            for y := cy to (cy + r) do
              for z := cz to (cz + r) do
                  if Random(2) = 0 Then
                    begin
                      move(id, x, y, z);
                      pickBlock(id);
                    end;  
        end;
        
    	log(id, '*** I am Done! Happy to explode some blocks!!');
    
    end.

Sound for this block: 

bomb.png.0.wav

(origina name is mixkit-sea-mine-explosion-1184.wav from https://mixkit.co/free-sound-effects/explosion/)