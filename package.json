
const express = require('express');
const http = require('http');
const { Server } = require('socket.io');

const app = express();
const server = http.createServer(app);
const io = new Server(server);

app.use(express.static('public'));

const rooms = new Map();

const makeCode = () =>
  Math.random().toString(36).slice(2, 8).toUpperCase();

function view(r) {
  return {
    questionNo: r.questionNo,
    phase: r.phase,
    buzzedBy: r.buzzedBy,
    hostId: r.hostId,
    statusText: r.statusText,
    players: r.players.map(p => ({
      id: p.id,
      name: p.name
    }))
  };
}

function send(r) {
  io.to(r.code).emit('state', view(r));
}

io.on('connection', socket => {
  socket.on('createRoom', ({ name }, cb) => {
    if (!name?.trim()) {
      return cb({ ok: false, error: '名前を入力してください' });
    }

    let c;
    do {
      c = makeCode();
    } while (rooms.has(c));

    const r = {
      code: c,
      players: [{ id: socket.id, name: name.trim() }],
      hostId: socket.id,
      questionNo: 1,
      phase: 'idle',
      buzzedBy: null,
      statusText: '司会の開始を待っています'
    };

    rooms.set(c, r);
    socket.join(c);
    socket.data.room = c;
    cb({ ok: true, code: c });
    send(r);
  });

  socket.on('joinRoom', ({ name, code }, cb) => {
    const r = rooms.get(String(code || '').toUpperCase());

    if (!r) return cb({ ok: false, error: 'ルームが見つかりません' });
    if (r.players.length >= 4) return cb({ ok: false, error: '満員です（最大4人）' });
    if (!name?.trim()) return cb({ ok: false, error: '名前を入力してください' });
    if (r.players.some(p => p.name === name.trim())) {
      return cb({ ok: false, error: '同じ名前の参加者がいます' });
    }

    r.players.push({ id: socket.id, name: name.trim() });
    socket.join(r.code);
    socket.data.room = r.code;
    cb({ ok: true });
    send(r);
  });

  socket.on('hostAction', a => {
    const r = rooms.get(socket.data.room);
    if (!r || r.hostId !== socket.id) return;

    if (a.type === 'open') {
      r.phase = 'open';
      r.buzzedBy = null;
      r.statusText = '早押し受付中';
    }

    if (a.type === 'reset') {
      r.phase = 'idle';
      r.buzzedBy = null;
      r.statusText = '回答権をリセットしました';
    }

    if (a.type === 'next') {
      if (r.phase === 'open') return;
      r.questionNo++;
      r.phase = 'idle';
      r.buzzedBy = null;
      r.statusText = '次の問題。司会の開始を待っています';
    }

    if (a.type === 'changeHost') {
      if (r.players.length < 2) return;
      const i = r.players.findIndex(p => p.id === r.hostId);
      const next = r.players[(i + 1) % r.players.length];
      r.hostId = next.id;
      r.phase = 'idle';
      r.buzzedBy = null;
      r.statusText = next.name + ' さんが司会になりました';
    }

    send(r);
  });

  socket.on('buzz', () => {
    const r = rooms.get(socket.data.room);
    if (!r || r.phase !== 'open' || r.buzzedBy) return;

    r.buzzedBy = socket.id;
    r.phase = 'locked';

    const p = r.players.find(x => x.id === socket.id);
    r.statusText = (p?.name || '参加者') + ' が回答権を獲得';

    send(r);
  });

  socket.on('disconnect', () => {
    const r = rooms.get(socket.data.room);
    if (!r) return;

    r.players = r.players.filter(p => p.id !== socket.id);

    if (!r.players.length) {
      rooms.delete(r.code);
      return;
    }

    if (r.hostId === socket.id) {
      r.hostId = r.players[0].id;
      r.statusText = r.players[0].name + ' さんが司会になりました';
    }

    if (r.buzzedBy === socket.id) {
      r.buzzedBy = null;
      r.phase = 'idle';
      r.statusText = '回答者が退出したため受付をリセットしました';
    }

    send(r);
  });
});

server.listen(process.env.PORT || 3000, () => {
  console.log('Buzzer app running');
});
