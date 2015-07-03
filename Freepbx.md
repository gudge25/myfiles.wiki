Welcome to the myfiles wiki!


[from-internal-bitrix]
exten => _.,1,NoOp(${CALLERID(num)})
same => n,ExecIf($[ "${CALLERID(num):0:1}" = "0" ] ?Set(CALLERID(name)=38${CALLERID(num)}))
same => n,Goto(from-trunk,${EXTEN},1)