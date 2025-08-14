<template>
    <div>
        <h2>语音识别</h2>
        <button @click="startListening" :disabled="isListening">🎤 开始录音</button>
        <button @click="stopListening" :disabled="!isListening">⏹️ 停止录音</button>

        <div v-if="transcript" class="result">
            <strong>识别结果：</strong>
            <p>{{ transcript }}</p>
        </div>
    </div>
</template>

<script>
export default {
    data() {
        return {
            isListening: false,
            transcript: '',
            recognition: null
        };
    },
    methods: {
        startListening() {
            // ✅ 正确方式：通过 window 访问，避免全局变量声明
            const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;

            if (!SpeechRecognition) {
                alert('您的浏览器不支持语音识别，请使用 Chrome 或 Edge');
                return;
            }

            this.recognition = new SpeechRecognition();
            this.recognition.continuous = true;        // 持续监听
            this.recognition.interimResults = true;   // 显示中间结果
            this.recognition.lang = 'zh-CN';          // 设置中文

            this.recognition.onresult = (event) => {
                let finalTranscript = '';
                let interimTranscript = '';

                for (let i = event.resultIndex; i < event.results.length; i++) {
                    if (event.results[i].isFinal) {
                        finalTranscript += event.results[i][0].transcript;
                    } else {
                        interimTranscript += event.results[i][0].transcript;
                    }
                }

                // 显示最终 + 实时中间结果
                this.transcript = finalTranscript + (interimTranscript ? ' 🎙️ ' + interimTranscript : '');
            };

            this.recognition.onerror = (event) => {
                console.error('语音识别错误:', event.error);

                switch (event.error) {
                    case 'not-allowed':
                    case 'service-not-allowed':
                        alert('麦克风权限被拒绝，请检查浏览器或系统设置');
                        break;
                    case 'no-speech':
                        // 没有检测到语音，可以忽略
                        break;
                    case 'audio-capture':
                        alert('无法访问麦克风，请检查设备是否正常');
                        break;
                    case 'bad-grammar':
                    case 'language-not-supported':
                        alert('语音识别服务出错，请稍后再试');
                        break;
                    default:
                        alert('语音识别失败: ' + event.error);
                }
            };

            this.recognition.onend = () => {
                this.isListening = false;
            };

            this.recognition.start();
            this.isListening = true;
        },
        stopListening() {
            if (this.recognition && this.isListening) {
                this.recognition.stop();
                this.isListening = false;
            }
        }
    }
};
</script>

<style scoped>
button {
    margin: 10px;
    padding: 10px 20px;
    font-size: 16px;
}

.result {
    margin-top: 20px;
    padding: 15px;
    background: #f0f0f0;
    border-radius: 8px;
    text-align: left;
}
</style>