from pymodbus import framer
from pymodbus.client import ModbusTcpClient,ModbusSerialClient
from pymodbus.client import ModbusBaseClient as cltlib

ip='192.168.1.251'
port = 502
slave_id=2

rtu_port = '/dev/pts/8'


tcp_client = ModbusTcpClient(ip,port=port)
rtu_client = ModbusSerialClient(port=rtu_port,framer=framer.FramerType.RTU,baudrate=9600,timeout=3)

print(tcp_client.connect())

read_Data =tcp_client.read_holding_registers(address=5032,count=10,slave=1)

start = 5032   # the address passed to read_holding_registers

if read_Data.isError():
    print("read failed:", read_Data)
else:
    print("hex:", [f"0x{r:04X}" for r in read_Data.registers])

    # one line per register: address, hex, unsigned and signed value
    for i, r in enumerate(read_Data.registers):
        signed = r - 0x10000 if r & 0x8000 else r
        print(f"addr {start + i}  (doc reg {start + i + 1})  0x{r:04X}  u16={r:<5}  s16={signed}")



