# janken


import socket

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

server.bind(("0.0.0.0", 5000))
server.listen(2)

print("プレイヤー待機中...")

players = []

for i in range(2):
    conn, addr = server.accept()
    players.append(conn)
    print(f"PC{i+1} 接続完了")

hands = []

# 2人の手を受信
for i, conn in enumerate(players):
    data = conn.recv(1024).decode()
    hands.append(data)
    print(f"PC{i+1}: {data}")

# 勝敗判定
p1, p2 = hands

if p1 == p2:
    result = "あいこ"

elif (p1 == "1" and p2 == "2") or \
     (p1 == "2" and p2 == "3") or \
     (p1 == "3" and p2 == "1"):
    result = "PC1の勝ち！"

else:
    result = "PC2の勝ち！"

print(result)

# 両PCに結果を送信
for conn in players:
    conn.send(result.encode())
    conn.close()

server.close()
