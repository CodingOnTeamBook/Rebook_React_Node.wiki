# client-page
```javascript
//내용 담기
const [description, setDescription] = useState('');
//내용을 updateText에 저장 후 서버에서 받은 filePath값 저장
const fetchDescriptionPath = async () => {
    const textData = {
      text: description,
    };
    const { data } = await axios.post(`${SERVER_URL}/updateText`, textData);
    if (data.success) {
      return data.filePath;
    } else {
      throw data.err;
    }
  };
//html 태그 지우기( summary 만들 때 쓰려고 만들어둠. )
const removeHTMLTags = (text: string) => {
    return text.replace(/(<([^>]+)>)/gi, '').substring(0, 50);
};
//전체 보낼 때 그 전에 fetchDescripttionPath 불러서 filepath값으로 받아오기
 const onSubmit = async (event: React.MouseEvent<HTMLButtonElement>) => {
    event.preventDefault();
    try {
      const descriptionPath = await fetchDescriptionPath();
      const summary = removeHTMLTags(description); //summary 얻는 방법
      const formData = {
        info: descriptionPath,
        summary,
        그 외 블라블라
      };
  /// 이 다음은 모든 정보 formData에 넣어서 post방식으로 서버에 전송
```

# client-component 웹 에디터 부분
```javascript
import React from 'react';
import styled from 'styled-components';
import ReactQuill from 'react-quill';
import 'react-quill/dist/quill.snow.css';

const Container = styled.div`
  width: 100%;
  height: 650px;
  margin-top: 0.5rem;
  & h1,
  h2,
  h3,
  h4,
  ul,
  ol,
  li,
  blockquote,
  em,
  a {
    margin: revert;
    padding: revert;
    border: revert;
    font-size: revert;
    font: revert;
    vertical-align: revert;
    list-style: revert;
  }
  & blockquote {
    border-left: 4px solid #ccc;
    margin-bottom: 5px;
    margin-top: 5px;
    padding-left: 16px;
  }
  & h1 {
    font-size: 2em;
  }
  & h2 {
    font-size: 1.5em;
  }
`;

interface IProps {
  value: string;
  submitValue: React.Dispatch<React.SetStateAction<string>>;
}

const DescriptionInput = ({ value, submitValue }: IProps) => {
  const modules = {
    toolbar: [
      [{ font: [] }],
      [{ header: [1, 2, 3, false] }],
      ['bold', 'italic', 'underline', 'strike', 'blockquote'],
      [
        { list: 'ordered' },
        { list: 'bullet' },
        { indent: '-1' },
        { indent: '+1' },
      ],
      ['link'],
      [{ align: [] }, { color: [] }, { background: [] }],
      ['clean'],
    ],
  };

  const formats = [
    'font',
    'header',
    'bold',
    'italic',
    'underline',
    'strike',
    'blockquote',
    'list',
    'bullet',
    'indent',
    'link',
    'image',
    'align',
    'color',
    'background',
  ];

  return (
    <Container>
      <ReactQuill
        style={{ height: '600px' }}
        theme="snow"
        modules={modules}
        formats={formats}
        value={value || ''}
        onChange={(content, delta, source, editor) =>
          submitValue(editor.getHTML())
        }
      />
    </Container>
  );
};

export default DescriptionInput;
```



# server - file저장 부분
```javascript
router.post('/updateText', (req: Request, res: Response) => {
  const { text } = req.body;
  const filePath = `uploads/projects/descriptions/${Date.now()}_desc.txt`;
  fs.writeFile(filePath, text, (err: Error) => {
    if (err) {
      return res.json({ success: false, err });
    }
    return res.status(200).json({
      success: true,
      filePath,
    });
  });
});
```


# client-에서 다시 보여주기
서버쪽에서는 파일 path만 알려줌.
```javascript
const Description = styled.div`
  & h1,
  h2,
  h3,
  h4,
  ul,
  ol,
  li,
  blockquote,
  em,
  a {
    margin: revert;
    padding: revert;
    border: revert;
    font-size: revert;
    font: revert;
    vertical-align: revert;
    list-style: revert;
  }
  & blockquote {
    border-left: 4px solid #ccc;
    margin-bottom: 5px;
    margin-top: 5px;
    padding-left: 16px;
  }
  & h1 {
    font-size: 2em;
  }
  & h2 {
    font-size: 1.5em;
  }
`;
<Description dangerouslySetInnerHTML={{ __html: info }} />
```