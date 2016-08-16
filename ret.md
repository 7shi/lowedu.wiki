Ret

概要

CallsまたはCallgを用いた関数呼び出しから呼び出し元に戻る．
基本的にはCalls/Callgの逆の振る舞いをする

レジスタの復元
スタックポインタのアライメントを復元
AP, FP, SP, PCは必ず復元
その他のレジスタはCalls/Callgの時にスタックに積んだ値による
PSWを復元
Callsから呼ばれた場合はスタックから引数を削除
処理

スタックポインタ

Calls/Callg呼出し後の処理ではスタックが使われているため，Calls/Callg直後はSP=FP
であったSPがずれている．FPはずれない(ようにコンパイラが制御する)のでSP = FP + 4
とする．この+4は，Calls/Callgを呼び出した時，最後にInt型で0を積むため，それに合わせている．

エントリーマスク情報の取得

Calls/Callgでは最後にエントリーマスクやPSWの情報を保存した4バイトをスタックに積んでいた．
そのため，その情報をスタックからPOPする．

AP, FP, PC

Calls/Callgでは，PC, FP, APの順でスタックに積んだので，逆順でスタックからPOPする

その他レジスタの復元

エントリーマスクなどの情報をもとに，その16〜27ビットまでを参照し，ビットが立っているレジスタ(r0~r11)を
復元する．

スタックポインタのアライメントを復元

エントリーマスク情報の30, 31ビットをもとに，スタックポインタのアライメントを戻す．

PSWの復元

エントリーマスク情報の0〜15ビットまでを参照し，PSWを復元する

スタックから引数を削除

エントリーマスク情報の29ビット目が1の場合にはCallsから呼ばれたことを意味する．
スタックから引数の数をPOP後，引数の数分だけスタックからPOPして関数呼び出しに
用いた引数をスタックから削除する．その結果，SPの値が呼び出し前に戻る．

実装(Java)

上記の処理を実装する．

Ret
    int retPc;
    reg[sp] = reg[fp] + 4;   // スタックポインタ処理
    int maskinfo = popInt(); //エントリーマスク情報の取得
    
    byte last2bit = (byte)((maskinfo >> 30) & 3); // アライメント情報の取得
    boolean callsFlg = ((maskinfo >> 29) & 1) == 1; // calls/callg判定
    short regMask = (short)((maskinfo >> 16) & 0xfff); // 復元するレジスタ情報の取得
    
    psl &= 0xffff0000;
    psl |= (maskinfo & 0xffff); // PSWの復元
    
    // AP, FP, PCの復元
    reg[ap] = popInt();
    reg[fp] = popInt();
    setPc(retPc = popInt());

    // ビットが立っているレジスタの復元
    for (int i = 0; i <= 11; ++i, regMask >>= 1) {
        if ((regMask & 1) == 1) {
            reg[i] = popInt();            // restore r0-r11 based on the entry mask
        }               
    }

    reg[sp] += last2bit; // SPのアライメント処理

    if (callsFlg) { 　　　　　　　　　　　　　// callsで呼ばれた場合
        int argnum = popInt();            // 引数の数を削除
        reg[sp] += (argnum & 0xff) << 2;  // 引数を削除
    }           
    break;
