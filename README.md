# jankenserver


import socket
import threading

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind(("0.0.0.0", 5000))
server.listen()

waiting = []
player_count = 0

def match(p1, p2):
    print("試合開始！")

    # 両者に開始を通知
    p1.send("START".encode())
    p2.send("START".encode())

    # 2人の手を受信
    hand1 = int(p1.recv(1024).decode())
    hand2 = int(p2.recv(1024).decode())

    print("PC1:", hand1)
    print("PC2:", hand2)

    # 勝敗判定
    if hand1 == hand2:
        result = "あいこ"

    elif (hand1 == 1 and hand2 == 2) or \
         (hand1 == 2 and hand2 == 3) or \
         (hand1 == 3 and hand2 == 1):
        result = "PC1の勝ち！"

    else:
        result = "PC2の勝ち！"

    # 結果送信
    p1.send(result.encode())
    p2.send(result.encode())

    p1.close()
    p2.close()

while True:
    conn, addr = server.accept()

    player_count += 1
    print(f"PC{player_count} 接続:", addr)

    conn.send("WAIT".encode())

    waiting.append(conn)

    # 2人揃ったらマッチング
    if len(waiting) >= 2:
        p1 = waiting.pop(0)
        p2 = waiting.pop(0)

        threading.Thread(
            target=match,
            args=(p1, p2)
        ).start()


#client


import socket

client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

client.connect(("127.0.0.1", 5000))

print("サーバーに接続しました")

# 待機通知を受信
status = client.recv(1024).decode()

if status == "WAIT":
    print("対戦相手を待っています...")

# マッチング通知を受信
status = client.recv(1024).decode()

if status == "START":
    print("対戦開始！")

    while True:
        try:
            hand = int(input("1:グー 2:チョキ 3:パー > "))

            if hand in [1, 2, 3]:
                break

            print("1～3を入力してください")

        except ValueError:
            print("数字を入力してください")

    # 手を送信
    client.send(str(hand).encode())

    # 結果を受信
    result = client.recv(1024).decode()

    print("結果:", result)

client.close()




